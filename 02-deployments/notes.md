## Deployment, ReplicaSet and Pods

1. How many Deployments do you have? 
- 1

2. How many ReplicaSets?
- 1 per deployment

3. Who created the ReplicaSet?
- The deployment, _automagically_

4. Which Deployment owns the ReplicaSet?
```sh
$ kubectl describe replicaset
    Name:           nginx-69b9cdbbdd
    Controlled By:  Deployment/nginx
```

5. How does Kubernetes know which Pods belong to the ReplicaSet?
- Replicaset has "Selector: app=nginx" and pods have "Labels: app=nginx"

## Manual scale of a deployment
```sh
kubectl scale deployment nginx-demo --replicas=5
```
This introduces an IaC drift.

## Self healing
```sh
kubectl get pods -l app=nginx-demo
kubectl delete pod nginx-demo-5d5c894854-kjdhd
kubectl get pods -l app=nginx-demo
```
> It's specifically the ReplicaSet controller that detects the discrepancy and creates the replacement—not the scheduler or the Deployment controller.

|Component	|Responsibility|
| -- | -- |
|Deployment controller|	Manages Deployment revisions and ReplicaSets|
|ReplicaSet controller|	Maintains the desired number of Pods|
|Scheduler|	Assigns unscheduled Pods to nodes|
|Kubelet	|Ensures assigned Pods' containers are running|

## Rolling updates
```sh
kubectl get deployment nginx-demo -o jsonpath='{.spec.template.spec.containers[0].image}' # nginx:1.27
```
Change `image: nginx:1.27` to `image: nginx:1.28` in [nginx-deployment.yml](nginx-deployment.yaml)

Apply and watch rollout:
```sh
kubectl apply -f nginx-deployment.yaml

kubectl rollout status deployment/nginx-demo
kubectl get replicasets
kubectl get pods -l app=nginx-demo
kubectl describe replicaset
```
New replicaset created, old scaled to zero

Check history and latest revision
```sh
kubectl rollout history deployment/nginx-demo
kubectl rollout history deployment/nginx-demo --revision=1 # nginx:1.27
kubectl rollout history deployment/nginx-demo --revision=2 # nginx:1.28
```

## Rollback
```sh
kubectl rollout undo deployment/nginx-demo
```
Scales old replicaset up to 5 again, deploying image 1.27, and scales down new replicaset.

A new rolling update is created:
```sh
❯ kubectl rollout history deployment/nginx-demo
deployment.apps/nginx-demo
REVISION  CHANGE-CAUSE
2         <none>
3         <none>

kubectl rollout history deployment/nginx-demo --revision=2 # nginx:1.28
kubectl rollout history deployment/nginx-demo --revision=3 # nginx:1.27
```
This allows undoing event the rollback.

## maxSurge and maxUnavailable
In a Kubernetes RollingUpdate deployment, maxSurge and maxUnavailable control how fast pods are swapped and how much extra or missing capacity is allowed during the rollout—both default to 25%.
- maxSurge: The maximum number of extra pods allowed above spec.replicas while updating (can be an integer or a percentage).
- maxUnavailable: The maximum number of pods allowed to be down or not ready below spec.replicas during the update (can be an integer or a percentage).