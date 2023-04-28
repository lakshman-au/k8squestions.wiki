## Static  Pods
* Static pods are pods that are managed directly by the kubelet on a worker node. They are defined by a static pod manifest file that is placed in a specific directory on the worker node's file system. The kubelet reads this file and starts the pod automatically, without needing to communicate with the Kubernetes API server. 
* Static pods are typically used for simple, standalone workloads that don't need to be managed by the Kubernetes control plane, or for bootstrapping components like the kubelet itself. 
* Static pods are not scalable or easily updatable, as each pod is tied to a specific worker node.

To create a static pod, you need to create a manifest file in YAML format that describes the pod's configuration, and then place that file in a specific directory on the worker node's file system. The kubelet on that node will read the file and start the pod automatically.

Here are the steps to create a static pod:

1. Create a YAML file that describes your pod's configuration. For example, you can create a file called `mypod.yaml` with the following contents:

```
apiVersion: v1
kind: Pod
metadata:
  name: mypod
spec:
  containers:
  - name: mycontainer
    image: nginx
```

This YAML file specifies a Pod named `mypod` with a single container that runs the `nginx` image.

2. Save the YAML file to the `/etc/kubernetes/manifests/` directory on the worker node's file system. This directory is the default location for static pod manifests. For example, you can run the following command to copy the file to the correct directory:

```
sudo cp mypod.yaml /etc/kubernetes/manifests/
```

3. The kubelet on the worker node will read the manifest file and start the pod automatically. You can check the status of the pod by running the following command:

```
kubectl get pods
```

This should show the `mypod` pod in the `Running` state.

**Note that static pods are tied to a specific worker node, so if you want to run the same pod on multiple nodes, you need to create a separate manifest file for each node and place it in the `/etc/kubernetes/manifests/` directory on that node's file system.**

Questions On Static Pods

**1. How do you specify the location of the static pod manifest file?**

By default, the kubelet looks for static pod manifest files in the directory `/etc/kubernetes/manifests` on the worker node where it is running. However, you can specify a different directory using the `--pod-manifest-path` flag when you start the kubelet.

**2. Can you use labels and selectors with static pods?**

No, you cannot use labels and selectors with static pods, since they are not part of the Kubernetes API and are not managed by the Kubernetes control plane.

**3. How do you delete a static pod?**

To delete a static pod, you simply need to delete the manifest file that defines it from the directory where the kubelet is looking for static pod manifest files. For example, if your static pod manifest file is named `mypod.yaml` and is located in `/etc/kubernetes/manifests`, you can delete it using the following command:

```
sudo rm /etc/kubernetes/manifests/mypod.yaml
```

The kubelet will detect the deletion of the file and remove the pod from the worker node.

**4. Can you use resource limits and requests with static pods?**

Yes, you can use resource limits and requests with static pods, just like you would with regular pods. You can specify them in the container specification using the `resources` field. For example:

```
apiVersion: v1
kind: Pod
metadata:
  name: mypod
spec:
  containers:
  - name: mycontainer
    image: nginx
    resources:
      limits:
        cpu: "500m"
        memory: "256Mi"
      requests:
        cpu: "200m"
        memory: "128Mi"
```

This would set a CPU limit of 500 milli-CPUs and a memory limit of 256 megabytes, and a CPU request of 200 milli-CPUs and a memory request of 128 megabytes for the container in the `mypod` static pod.

**5. How do you troubleshoot a static pod that is not running?**

If a static pod is not running, you can check the kubelet logs on the worker node where it is running to see if there are any error messages that might indicate the problem. You can also check the container logs using the `docker logs` or `podman logs` command (depending on your container runtime) to see if there are any error messages or other issues with the container itself. Finally, you can try deleting the static pod manifest file and letting the kubelet recreate it to see if that resolves the issue.
