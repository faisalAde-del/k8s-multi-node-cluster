S# Kubernetes Multi-Node Cluster Setup

A production-ready Kubernetes cluster with 3 nodes (1 master + 2 worker nodes) running on Ubuntu 24.04.

## Architecture

- *Master Node*: Control plane running Kubernetes v1.28.1
- *Worker Nodes*: 
  - node1: v1.28.15
  - node11: v1.28.15
- *CNI*: Calico v3.27.2
- *Container Runtime*: containerd 1.7.28

## Cluster Components

- ReplicationController for application deployment
- NodePort Service for external access
- Calico for pod networking

## Prerequisites

- Ubuntu 24.04 LTS
- 2 GB RAM minimum per node
- Network connectivity between nodes
- Root or sudo access

## Installation Steps

### 1. Initialize Master Node

```bash
sudo kubeadm init --pod-network-cidr=10.244.0.0/16

### 2. Install Calico CNI

kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml

### 3. Join WorkerNodes

kubeadm token create --print-join-command

Run the output command on worker nodes with sudo.
Deployed Application
The cluster runs a Java web application:
	•	Image: mylandmarktech/java-web-app
	•	Replicas: 3
	•	Access: NodePort 31000
Troubleshooting
Node Shows NotReady
If a node shows NotReady status:
# On the affected node
sudo systemctl restart containerd
sudo systemctl restart kubelet

CNI Plugin Not Initialized
Check CNI configuration:

ls -la /etc/cni/net.d/

Verify Deployment

kubectl get nodes
kubectl get pods -n dev
kubectl get svc -n dev	
