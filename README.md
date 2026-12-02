1. **Create a Pod:** Write a YAML file named `pod1.yaml` to create a Pod named `nginx-pod` using the `nginx` image. Apply the YAML file and verify the Pod.

2. **Two containers:** Create a Pod named `multi-pod` with two containers: `container-1` using `nginx` and `container-2` using `ubuntu`. Declare port `80` for the first container.

3. **Container command:** Create a Pod named `command-pod` with a BusyBox container that executes `echo Hello Kubernetes` using the `command` field.

4. **Port forwarding:** Create an Nginx Pod named `web-pod`. Forward host port `8080` to container port `80` and open the application in a browser.

`kubectl wait --for=condition=Ready pod/web-pod`<br>
`kubectl port-forward pod/web-pod 8080:80`


6. **Execute inside a container:** Create a Pod named `ubuntu-pod` with an Ubuntu container. Execute `/bin/bash` inside the container using `kubectl exec`.

7. **Web server & helper container:** A developer wants to run a web server and a helper container inside the same Pod. Create a Pod named `app-pod` with an Nginx container and an Ubuntu container. The Ubuntu container should execute `sleep 3600`. Apply the YAML and execute a command inside the Ubuntu container.
