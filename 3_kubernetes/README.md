app source: https://github.com/docker/awesome-compose/tree/master/react-express-mysql

```
docker build --load --target development -t mromanets/react-express-backend:1.0 ./backend
docker build --load --target development -t mromanets/react-express-frontend:1.0 ./frontend

docker login

docker push mromanets/react-express-backend:1.0
docker push mromanets/react-express-frontend:1.0
```

```
Git Bash: echo -n "your_password" | base64
```

```
kubectl get nodes
kubectl apply -f k8s/secret.yaml -f k8s/configmap.yaml
kubectl apply -f k8s/mysql-service.yaml -f k8s/mysql-statefulset.yaml
kubectl rollout status statefulset/mysql
kubectl apply -f k8s/backend-service.yaml -f k8s/backend-deployment.yaml
kubectl rollout status deployment/backend-deployment
kubectl apply -f k8s/frontend-service.yaml -f k8s/frontend-deployment.yaml
kubectl rollout status deployment/frontend-deployment
kubectl get pods,svc,pvc
```
