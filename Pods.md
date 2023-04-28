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

[Static Pods Questions](https://github.com/lakshman-au/k8squestions/wiki/Static-Pods-Questions)
