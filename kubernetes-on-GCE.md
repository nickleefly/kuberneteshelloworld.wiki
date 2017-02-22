http://omerio.com/2016/01/02/getting-started-with-kubernetes-on-google-container-engine/
https://github.com/omerio/kubernetes-graphviz

some example yaml files in [docs/tutorials/connecting-apps](https://github.com/kubernetes/kubernetes.github.io/tree/master/docs/tutorials/connecting-apps)
```
gcloud container clusters create my-app
gcloud container clusters create my-app \
--num-nodes 3 \
--machine-type n1-standard-1
gcloud container clusters describe my-app
```

Deploying the Pods

* backend-controller.yaml – Replication Controller “backend-contr” for the backend Pods, this will deploy two Pods.
* frontend-controller.yaml – Replication Controller “frontend-contr” for the frontend Pods, this will deploy three Pods.
* backend-service.yaml – Service “backend-service” to load balance the backend Pods.
* frontend-service.yaml – Service “frontend-service” an external load balancer for the frontend Pods that allows Web traffic.

We deploy the Replication Controller and backend Pods by running the following command:

`kubectl create -f backend-controller.yaml`

And verify that this Replication Controller is created

```
kubectl get rc

kubectl get pods -o wide


gcloud compute ssh gke-node-****
sudo docker ps

kubectl create -f frontend-controller.yaml

kubectl get rc
kubectl get pods -o wide

gcloud compute ssh gke-node-****
sudo docker ps
sudo docker kill container-sha
```

As you can see, after a short while the container we’ve killed has been replaced with a new one. Now let’s check the status of all Pods
sudo docker ps

```
kubectl get pods

kubectl scale rc frontend-contr --replicas=5
```

Deploying the Backend Service

```
kubectl create -f backend-service.yaml

kubectl get services

gcloud compute ssh gke-node-****
sudo docker ps

sudo docker exec -it docker-container-sha bash
nslookup backend-service-name-in-your-yaml
```

Deploying the Frontend Service

```
kubectl create -f frontend-service.yaml
kubectl get services
kubectl describe services fronted-service-name-in-your-yaml
```

Verifying Services Load Balancing
GCP -> Network -> Network Load Balancing

Clean Up

```
kubectl delete services frontend-service-name-in-your-yaml

gcloud container clusters delete my-app
```