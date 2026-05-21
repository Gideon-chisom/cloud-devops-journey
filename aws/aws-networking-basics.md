# AWS Networking Basics

## Concepts Learned

- VPC
- Public and Private Subnets
- Route Tables
- Internet Gateway
- NAT Gateway
- Security Groups
- NACLs

---

# Public Subnets

Used for:
- Load Balancers
- Internet-facing resources

---

# Private Subnets

Used for:
- Kubernetes worker nodes
- Internal workloads

---

# Security Groups

Acts as virtual firewalls for AWS resources.

---

# Important Lesson

Kubernetes networking problems are often tied to:
- subnet configuration,
- routing,
- or security group rules.
