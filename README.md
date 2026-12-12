# Fullstack_Final_Documentation

## Docker
```
docker build -t service:latest .
```
```
docker tag service:latest <your-dockerhub-username>/service:latest
```
```
docker push <your-dockerhub-username>/service:latest
```
## Kubectl
```
kubectl apply -f config-maps.yaml
```
```
kubectl get configmap rabbitmq-enabled-plugins
```
```
kubectl apply -f aps-all-in-one.yaml
```
```
kubectl delete -f aps-all-in-one.yaml
```
```
kubectl get pods
```
```
kubectl get services
```
