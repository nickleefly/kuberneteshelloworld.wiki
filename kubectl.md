```
kubectl get --all-namespaces services
kubectl get --all-namespaces pods
kubectl cluster-info dump
kubectl create -f deployment.yaml
kubectl get pods -l app=nginx
kubectl apply -f deployment-update.yaml
kubectl apply -f deployment-scale.yaml
kubectl options
kubectl get deployments nginx-deployment
kubectl describe deployments nginx-deployment
kubectl expose deployment nginx-deployment --type=NodePort --name=nginx-service
kubectl describe services nginx-service
kubectl get pods --selector="app=nginx" --output=wide
kubectl get services kubernetes
kubectl get pods --output=wide
kubectl get replicasets
kubectl describe replicasets
kubectl describe pod nginx
kubectl get services
kubectl get services nginx-service
kubectl get nodes
kubectl get --help
kubectl get rc,services
kubectl get rc,services -o wide
kubectl get nodes -o wide
kubectl get pods
kubectl get svc
kubectl get svc kubernetes
kubectl get svc nginx-service
kubectl get pods -o wide
kubectl scale rc show-rc --replicas=5
```

[kubectl scale](https://kubernetes.io/docs/user-guide/kubectl/kubectl_scale/)