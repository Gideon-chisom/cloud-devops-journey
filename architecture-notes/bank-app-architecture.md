# Bank Application Architecture

## Overview

A cloud-native banking application deployed on AWS using Kubernetes and GitOps principles.

---

# Core Stack

- Amazon EKS
- Terraform
- Docker
- GitHub Actions
- ArgoCD
- NGINX Ingress Controller
- Cert-Manager
- Amazon ECR

---

# Deployment Flow

## Infrastructure Layer

Terraform provisions:
- VPC
- Subnets
- EKS Cluster
- Node Groups
- IAM Roles
- Networking resources

---

## CI/CD Layer

GitHub Actions:
- builds Docker images,
- pushes images to ECR,
- updates Kubernetes manifests.

---

## GitOps Layer

ArgoCD monitors manifest changes and automatically synchronizes deployments into the Kubernetes cluster.

---

## Networking Layer

NGINX Ingress Controller exposes services externally.

Cert-Manager manages SSL/TLS certificates automatically using Let's Encrypt.

---

# Key Learning Areas

- Infrastructure as Code
- Kubernetes operations
- GitOps workflows
- EKS troubleshooting
- CI/CD automation
- Cloud networking
- Container orchestration
