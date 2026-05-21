# GitHub Actions Permission Errors

## Docker Socket Permission Error

### Error

```bash
permission denied while trying to connect to the docker API socket
```

### Cause

The GitHub Actions runner user lacked Docker group permissions.

### Fix

```bash
sudo usermod -aG docker ubuntu
newgrp docker
```

---

## Git Push 403 Error

### Error

```bash
remote: Permission to <repo> denied to github-actions[bot]
```

### Cause

The workflow lacked repository write permissions.

### Fix

Added workflow permissions:

```yaml
permissions:
  contents: write
```

and authenticated properly before pushing changes.
