## Cluster architecture

- Distribution: Kind
- Kubernetes version: v1.37.0
- Nodes: 1
- Node role: control-plane
- Workloads: 5 Nginx Pods

## Observations

Kind creates Kubernetes nodes as Docker containers.

This cluster has a single node performing both control-plane
and worker responsibilities.

Application workloads can be scheduled on this node because
it does not have a scheduling-blocking taint.

## Production comparison

In Amazon EKS, AWS manages the Kubernetes control plane.
Worker nodes are provisioned separately through managed
node groups, self-managed nodes, or Fargate.

## Quiz
1. **What is the control plane?** 
Special Node that controls whole cluster. Contains API Server, Scheduler and etcd.

2. **What is the responsibility of the API Server?** 
Exposes Kubernetes API. Allows connections from kubectl

3. **What does the Scheduler do?** 
Gets pods not assigned to nodes, check requirements (e.g RAM) and assigns them to nodes.

4. **What is etcd responsible for?** 
Key/Value DB with cluster status

5. **What runs on a worker node?** 
Kubelet

6. **What is kubelet's responsibility?** 
Run pods