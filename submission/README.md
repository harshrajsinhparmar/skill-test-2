# Microservices on Kubernetes (Minikube)

Four Node.js services (user, product, order, gateway) deployed on Minikube.
The gateway reaches the others by **Kubernetes Service DNS name**
(`user-service:3000`, `product-service:3001`, `order-service:3002`), so the Service
names in `services/` must not be renamed.

| Service | Port | Endpoints | Replicas |
|---|---|---|---|
| user-service | 3000 | `/users`, `/health` | 2 |
| product-service | 3001 | `/products`, `/health` | 2 |
| order-service | 3002 | `/orders` (GET/POST), `/health` | 1 (orders are kept in memory) |
| gateway-service | 3003 | `/api/users`, `/api/products`, `/api/orders`, `/health` | 2 |

All Services are `ClusterIP`. Every Deployment has requests/limits, env vars,
readiness + liveness probes on `/health`, and `app=<name>` labels/selectors.

## 1. Prerequisites
Docker, `kubectl`, `minikube`, and the source repo:
```bash
git clone https://github.com/mohanDevOps-arch/Microservices-Task.git
cd Microservices-Task/Microservices
```

## 2. Start Minikube
```bash
minikube start --driver=docker --cpus=2 --memory=3072
kubectl get nodes          # STATUS should be Ready
```

## 3. Build the images inside Minikube
Dockerfiles are in `dockerfiles/`. Point Docker at Minikube's daemon, then build each image from the cloned repo's service folder (the manifests use `imagePullPolicy: Never`, so no registry is needed).
Set `SRC` to the cloned `Microservices` folder and run from the submission folder:
```bash
eval $(minikube docker-env)        
  # PowerShell: & minikube -p minikube docker-env --shell powershell | Invoke-Expression
SRC=/path/to/Microservices-Task/Microservices

docker build -t user-service:1.0    -f dockerfiles/user-service.Dockerfile    $SRC/user-service
docker build -t product-service:1.0 -f dockerfiles/product-service.Dockerfile $SRC/product-service
docker build -t order-service:1.0   -f dockerfiles/order-service.Dockerfile   $SRC/order-service
docker build -t gateway-service:1.0 -f dockerfiles/gateway-service.Dockerfile $SRC/gateway-service
docker images | grep service
```

## 4. Deploy
From the submission folder:
```bash
kubectl apply -f services/
kubectl apply -f deployments/
kubectl rollout status deployment/user-service
kubectl rollout status deployment/product-service
kubectl rollout status deployment/order-service
kubectl rollout status deployment/gateway-service
kubectl get pods,svc -o wide          # -> screenshots/pods.png
```

## 5. Test
### Port-forward to the gateway
```bash
kubectl port-forward svc/gateway-service 3003:3003 &
curl localhost:3003/health
curl localhost:3003/api/users
curl localhost:3003/api/products
curl -X POST localhost:3003/api/orders -H 'Content-Type: application/json' -d '{"userId":1,"productId":2}'
curl localhost:3003/api/orders         # -> screenshots/service-test.png
```

### Inter-service communication from inside the cluster
```bash
kubectl run curl-test --rm -it --image=curlimages/curl --restart=Never -- \
  curl -s http://user-service:3000/users
kubectl run curl-test --rm -it --image=curlimages/curl --restart=Never -- \
  curl -s http://gateway-service:3003/api/products
```
Show that the gateway called the backends:
```bash
kubectl logs deploy/gateway-service
kubectl logs deploy/order-service       # -> screenshots/logs.png
```
Service discovery check:
```bash
kubectl get endpoints                    # every service lists pod IPs
```

## Troubleshooting
| Symptom | Fix |
|---|---|
| `ErrImagePull` / `ImagePullBackOff` | Images were built on the host Docker, not Minikube's. Re-run `eval $(minikube docker-env)` and rebuild. Check the tag is `:1.0`. |
| `CrashLoopBackOff` | `kubectl logs <pod>` and `kubectl describe pod <pod>`. Check the Dockerfile `CMD`. |
| Pod `Running` but `0/1` Ready | Readiness probe failing: `kubectl describe pod`; confirm `curl` to `/health` works via port-forward. |
| Gateway returns `{"error":"Error fetching users"}` | Backend Service missing or renamed. `kubectl get svc` and `kubectl get endpoints`; names must be exactly `user-service`, `product-service`, `order-service`. |
| Gateway can't resolve names | Everything must be in the same namespace (default). |
| Port-forward refuses connection | Previous forward still running: `pkill -f port-forward`. |
| Pods Pending | Not enough resources: start with more `--memory`/`--cpus`. |

## Cleanup
```bash
kubectl delete -f deployments/ -f services/
minikube stop
```

## Screenshots
`screenshots/pods.png`, `screenshots/logs.png`, `screenshots/service-test.png`
