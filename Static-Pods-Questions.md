

**1. How do static pods differ from regular pods?**

Static pods are created and managed directly by the kubelet on the worker node where they are running, while regular pods are created and managed by the Kubernetes control plane. This means that static pods are not visible to the Kubernetes API server and cannot be managed using `kubectl`.

**2. Why might you want to use static pods?**

Static pods can be useful in certain situations where you need to run a pod on a specific worker node, without involving the Kubernetes control plane. For example, you might want to run a system-level daemon that needs to be present on every worker node in the cluster, such as a monitoring agent or a network proxy.

**3. Can you use YAML or JSON to create a static pod?**

Yes, you can use either YAML or JSON to create a static pod manifest file. The kubelet can read and parse both formats.

**4. How do you specify environment variables for a static pod?**

You can specify environment variables for a static pod in the same way you would for a regular pod, using the `env` field in the container specification. For example, you could add the following to your pod manifest file:

```
apiVersion: v1
kind: Pod
metadata:
  name: mypod
spec:
  containers:
  - name: mycontainer
    image: nginx
    env:
    - name: MY_ENV_VAR
      value: "my value"
```

This would set the environment variable `MY_ENV_VAR` to the value `my value` for the container in the `mypod` static pod.

**5. How do you monitor static pods?**

Since static pods are not visible to the Kubernetes API server, you cannot use Kubernetes-specific monitoring tools like `kubectl` to monitor them. Instead, you will need to use other monitoring tools, such as those provided by your container runtime or system-level monitoring tools like Prometheus or Grafana. You can also use the kubelet logs on the worker node where the static pod is running to monitor its behavior.

**6. How do you specify the location of the static pod manifest file?**

By default, the kubelet looks for static pod manifest files in the directory `/etc/kubernetes/manifests` on the worker node where it is running. However, you can specify a different directory using the `--pod-manifest-path` flag when you start the kubelet.

**7. Can you use labels and selectors with static pods?**

No, you cannot use labels and selectors with static pods, since they are not part of the Kubernetes API and are not managed by the Kubernetes control plane.

**8. How do you delete a static pod?**

To delete a static pod, you simply need to delete the manifest file that defines it from the directory where the kubelet is looking for static pod manifest files. For example, if your static pod manifest file is named `mypod.yaml` and is located in `/etc/kubernetes/manifests`, you can delete it using the following command:

```
sudo rm /etc/kubernetes/manifests/mypod.yaml
```

The kubelet will detect the deletion of the file and remove the pod from the worker node.

**9. Can you use resource limits and requests with static pods?**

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

**10. How do you troubleshoot a static pod that is not running?**

If a static pod is not running, you can check the kubelet logs on the worker node where it is running to see if there are any error messages that might indicate the problem. You can also check the container logs using the `docker logs` or `podman logs` command (depending on your container runtime) to see if there are any error messages or other issues with the container itself. Finally, you can try deleting the static pod manifest file and letting the kubelet recreate it to see if that resolves the issue