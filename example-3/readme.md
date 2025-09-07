kubectl explain pods
kubectl create -f .\example-1\pod.yaml
kubectl get pods
kubectl describe pod
kubectl logs nginx
kubectl exec -it two-containers -c nginx-container -- /bin/bash

kubectl delete pod <pod-name> or kubectl delete -f pod1.yaml

kubectl get rc (ReplicationController)
kubectl scale rc <rc-name> --replicas=4
kubectl delete rc nginx --cascade=false # delete rc but not pods



## Example 2

kubectl get deployments
kubectl scale deployment nginx-deployment --replicas=2
kubectl scale replicasets nginx-deployment-96b9d695 --replicas=1
kubectl get replicasets --selector=app=nginx
kubectl describe deployment nginx-deployment
kubectl apply -f .\example-1\deployment-2.yaml
kubectl rollout history deployment/nginx-deployment
kubectl rollout history deployment/nginx-deployment --revision=2


## Example 3

kubectl logs my-nodejs-app --previous