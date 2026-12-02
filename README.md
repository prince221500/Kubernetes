# Kubernetes Pod Exercises

A collection of hands-on Kubernetes tasks and `kubectl` commands covering single-container Pods, multi-container Pods, custom commands, port forwarding, and interactive container execution.

---

## Prerequisites

- A running Kubernetes cluster (Minikube, Kind, Docker Desktop, or cloud cluster)
- `kubectl` CLI installed and configured

---

## 1. Create a Pod (`nginx-pod`)

Create a Pod named `nginx-pod` using the `nginx` image, and verify its status.

```bash
kubectl run nginx-pod --image=nginx:latest --port=80
kubectl get pods
kubectl describe pod nginx-pod
```

---

## 2. Two Containers (`multi-pod`)

Create a Pod named `multi-pod` with two containers: `container-1` using `nginx` (port `80`) and `container-2` using `ubuntu`.

```bash
kubectl get pod multi-pod
kubectl describe pod multi-pod
```

---

## 3. Container Command (`command-pod`)

Create a Pod named `command-pod` with a BusyBox container that executes `echo Hello Kubernetes` using the `command` field.

```bash
kubectl run command-pod --image=busybox:latest --restart=Never -- echo "Hello Kubernetes"
kubectl get pod command-pod
kubectl logs command-pod
```

---

## 4. Port Forwarding (`web-pod`)

Create an Nginx Pod named `web-pod`, forward host port `8080` to container port `80`, and open the application in a browser.

```bash
kubectl run web-pod --image=nginx:latest --port=80
kubectl wait --for=condition=Ready pod/web-pod
kubectl port-forward pod/web-pod 8080:80
```

Open `http://localhost:8080` in your browser to view the application.

---

## 5. Execute Inside a Container (`ubuntu-pod`)

Create a Pod named `ubuntu-pod` with an Ubuntu container and execute `/bin/bash` inside the container using `kubectl exec`.

```bash
kubectl run ubuntu-pod --image=ubuntu:latest -- sleep 3600
kubectl wait --for=condition=Ready pod/ubuntu-pod
kubectl exec -it ubuntu-pod -- /bin/bash
```

---

## 6. Web Server & Helper Container (`app-pod`)

Create a Pod named `app-pod` with an Nginx container and an Ubuntu container running `sleep 3600`, then execute a command inside the Ubuntu container.

```bash
kubectl get pod app-pod
kubectl exec app-pod -c ubuntu-container -- ls -la
kubectl exec -it app-pod -c ubuntu-container -- /bin/bash
```

---

## 7. Port Forwarding (`frontend-pod`)

Perform port forwarding from host port `8080` to container port `80` on `frontend-pod` and verify the application.

```bash
kubectl port-forward pod/frontend-pod 8080:80
```

Open `http://localhost:8080` in your browser (or run `curl http://localhost:8080` in another terminal) to verify the response.

---

## 8. Execute Inside a Specific Container (`web` and `helper`)

Specify the target container using the `-c` flag with `kubectl exec` to run `/bin/bash` inside the `helper` container:

```bash
kubectl exec -it <pod-name> -c helper -- /bin/bash
```

---

## 9. Multi-Container Pod with BusyBox Command (`tools-pod`)

Create a Pod named `tools-pod` with an Nginx container and a BusyBox container running `echo DevOps Practice`, then verify the output.

```bash
kubectl get pod tools-pod
kubectl logs tools-pod -c busybox-container
```

---

## 10. Two Nginx Containers in One Pod (`frontend` and `backend`)

Create a Pod with two Nginx containers named `frontend` (port `80`) and `backend` (port `8080`).

To execute a command inside each container, use `kubectl exec` with the `-c <container-name>` flag:

```bash
# Execute inside the frontend container
kubectl exec -it <pod-name> -c frontend -- /bin/bash

# Execute inside the backend container
kubectl exec -it <pod-name> -c backend -- /bin/bash
```

---

## Cleanup

Delete the Pods created during testing:

```bash
kubectl delete pod nginx-pod multi-pod command-pod web-pod ubuntu-pod app-pod tools-pod
```
