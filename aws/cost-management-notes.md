# AWS Cost Management Notes

## Important Observation

Amazon EKS control plane costs can become significant during long troubleshooting sessions.

---

# EKS Extended Support

Kubernetes version 1.32 entered extended support.

This introduced additional charges beyond normal EKS cluster pricing.

---

# Cost Optimization Practices

- Destroy unused infrastructure
- Stop idle EC2 instances
- Remove unused load balancers
- Monitor EKS version lifecycle
- Use appropriate instance sizing

---

# Important Lesson

Always monitor:
- EKS version support lifecycle,
- NAT Gateway costs,
- Load Balancer costs,
- and EC2 runtime duration.
