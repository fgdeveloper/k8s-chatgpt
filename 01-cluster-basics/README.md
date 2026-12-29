# Kubernetes Cluster Basics

## Prerequisites
- Docker
- kubectl
- Kind

All installed via `brew`:
```sh
brew install kubectl
brew install kind
brew install docker-desktop
brew install lazydocker
```

## Create cluster
```sh
kind create cluster --name learning
```

## Inspect cluster
```sh
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -A
kubectl get events -A
```

## Destroy cluster
```sh
kind delete cluster --name learning
```