# Amazon EKS Notes

## What is EKS?

Amazon Elastic Kubernetes Service (EKS) is a managed Kubernetes service provided by AWS.

EKS handles:
- control plane management,
- cluster availability,
- scaling,
- and Kubernetes API management.

---

# Components Used

## Control Plane

Managed by AWS.

## Worker Nodes

EC2 instances running Kubernetes workloads.

## Node Groups

Managed groups of worker nodes attached to the EKS cluster.

---

# Key Concepts Learned

- Cluster creation
- Node group scaling
- IAM integration
- Kubernetes authentication
- AWS networking for Kubernetes
- EKS addons
- Managed node groups

---

# Important Commands

```bash
aws eks update-kubeconfig \
  --name <cluster-name> \
  --region us-east-1
```

```bash
kubectl get nodes
```

```bash
kubectl get pods -A
```

---

# Lessons Learned

- EKS heavily depends on proper IAM configuration.
- Node sizing directly affects pod scheduling capacity.
- Kubernetes networking issues often trace back to AWS CNI limits.
