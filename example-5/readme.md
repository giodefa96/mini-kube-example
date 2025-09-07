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

## Example 4
kubectl create -f .\example-4\secret.yaml
kubectl get secrets
kubectl get secrets postgresql -o yaml

kubectl create -f .\example-4\deployment.yaml
kubectl get pods
kubectl exec <pod-name> -it /bin/sh
kubectl exec -it postgresql-6ccc77b8c4-psm8z -- /bin/sh

## Example 5
kubectl create -f .\example-5\service.yamls
kubectl get svc

Nel caso volessimo raggiungere un pod in esecuzione all'interno dello stesso namespace dobbiamo per esempio fare una curl a questo indirizzo curl -vvvk telnet://postgresql:5432


