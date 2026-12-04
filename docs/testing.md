# Testing & Validation Process

Validate the `pvc-rancher` wrapper chart statically before cluster installation, then verify dynamic PVC provisioning from a namespace enforcing Kubernetes `restricted` Pod Security Standards.

---

## 1. Static Validation (`hk`, Helm, & Trivy)

```sh
# Fetch locked upstream subchart dependency into deploy/helm/charts/
mise run helm-d

# Lint wrapper chart & render manifests
mise run helm-l
mise run helm-t

# Run all linters, secret scans, and Trivy IaC config scan
mise run hk
mise run trivy-config
```

---

## 2. Verify StorageClass and Controller

After installing [`deploy/helm/`](../deploy/helm/) (see [Deployment Methods](deployment.md)), confirm the namespace PSA labels, controller pod, and `StorageClass`:

```sh
# Verify namespace PSA labels
kubectl get ns local-path-storage --show-labels

# Verify controller pod is running
kubectl get pods -n local-path-storage -l app.kubernetes.io/name=local-path-provisioner

# Verify default StorageClass
kubectl get storageclass local-path
```

---

## 3. Testing PVC Provisioning (Restricted Workload Namespace)

To verify dynamic volume provisioning from a namespace enforcing `restricted` pod security:

### Apply a Test PVC and Restricted Pod

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: test-local-pvc
  namespace: default
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: local-path
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: test-local-pod
  namespace: default
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    runAsGroup: 10001
    fsGroup: 10001
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: writer
      image: docker.io/library/busybox:latest
      command: ["/bin/sh", "-c", "echo 'Hello from Talos!' > /data/message.txt && cat /data/message.txt && sleep 3600"]
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop:
            - ALL
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: test-local-pvc
```

```sh
kubectl apply -f test-pvc.yaml
```

### Verify Bound Status

Because `volumeBindingMode` is `WaitForFirstConsumer`, the PV is dynamically provisioned on the node where `test-local-pod` is scheduled:

```sh
# Check PVC status
kubectl get pvc test-local-pvc

# Check pod logs
kubectl logs test-local-pod

# Verify provisioner logs
kubectl logs -n local-path-storage -l app.kubernetes.io/name=local-path-provisioner
```

### Cleanup Test Resources

```sh
kubectl delete pod test-local-pod
kubectl delete pvc test-local-pvc
```
