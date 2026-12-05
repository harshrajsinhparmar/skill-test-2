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
The repo has no Dockerfiles, so create one per service and build against Minikube's Docker daemon
(the manifests use `imagePullPolicy: Never`, so no registry is needed).
```bash
eval $(minikube docker-env)          # Linux/macOS. PowerShell: & minikube -p minikube docker-env --shell powershell | Invoke-Expression

for s in user-service product-service order-service gateway-service; do
cat > $s/Dockerfile <<'DOCKER'
FROM node:18-alpine
WORKDIR /app
COPY package.json ./
RUN npm install --omit=dev
COPY app.js ./
CMD ["node", "app.js"]
DOCKER
docker build -t $s:1.0 $s/
done
docker images | grep -E "service"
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

## 6. Bonus: Ingress
```bash
minikube addons enable ingress
kubectl get pods -n ingress-nginx        # wait for controller Running
kubectl apply -f ingress/ingress.yaml
kubectl get ingress
```
Map the host name. With the Docker driver run `minikube tunnel` in a separate terminal and use `127.0.0.1`;
otherwise use `minikube ip`.
```bash
echo "127.0.0.1 microservices.local" | sudo tee -a /etc/hosts     # or: $(minikube ip)
curl http://microservices.local/api/users      # -> user-service
curl http://microservices.local/api/products   # -> product-service
curl http://microservices.local/api/orders     # -> order-service
curl http://microservices.local/health         # -> gateway-service (via "/")
```
The backends serve `/users`, `/products`, `/orders` without an `/api` prefix, so the ingress uses
`rewrite-target` with regex paths to strip `/api`. This needs two Ingress objects (the rewrite annotation is per-Ingress).

## Troubleshooting
| Symptom | Fix |
|---|---|
| `ErrImagePull` / `ImagePullBackOff` | Images were built on the host Docker, not Minikube's. Re-run `eval $(minikube docker-env)` and rebuild. Check the tag is `:1.0`. |
| `CrashLoopBackOff` | `kubectl logs <pod>` and `kubectl describe pod <pod>`. Check the Dockerfile `CMD`. |
| Pod `Running` but `0/1` Ready | Readiness probe failing: `kubectl describe pod`; confirm `curl` to `/health` works via port-forward. |
| Gateway returns `{"error":"Error fetching users"}` | Backend Service missing or renamed. `kubectl get svc` and `kubectl get endpoints`; names must be exactly `user-service`, `product-service`, `order-service`. |
| Gateway can't resolve names | Everything must be in the same namespace (default). |
| Port-forward refuses connection | Previous forward still running: `pkill -f port-forward`. |
| Ingress 404 / no address | Controller not ready (`kubectl get pods -n ingress-nginx`); missing hosts entry; `minikube tunnel` not running (Docker driver). |
| Pods Pending | Not enough resources: start with more `--memory`/`--cpus`. |

## Cleanup
```bash
kubectl delete -f ingress/ -f deployments/ -f services/
minikube stop
```

## Screenshots
`screenshots/pods.png`, `screenshots/logs.png`, `screenshots/service-test.png`
