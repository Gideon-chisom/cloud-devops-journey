# Useful kubectl Commands

## View Nodes

```bash
kubectl get nodes
```

---

## View Pods

```bash
kubectl get pods -A
```

---

## Describe Pod

```bash
kubectl describe pod <pod-name> -n <namespace>
```

---

## View Events

```bash
kubectl get events --sort-by=.metadata.creationTimestamp
```

---

## View Logs

```bash
kubectl logs <pod-name> -n <namespace>
```

---

# Important Lesson

`kubectl describe` and `kubectl get events` are often more useful than logs during scheduling and networking issues.
