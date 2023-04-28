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

If a static pod is not running, you can check the kubelet logs on the worker node where it is running to see if there are any error messages that might indicate the problem. You can also check the container logs using the `docker logs` or `podman logs` command (depending on your container runtime) to see if there are any error messages or other issues with the container itself. Finally, you can try deleting the static pod manifest file and letting the kubelet recreate it to see if that resolves the issue