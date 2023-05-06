### Persistent Volumes (PVs) and Persistent Volume Claims (PVCs) 

* A Persistent Volume is a storage resource in a Kubernetes cluster that can be used by Pods to store data. A PV is created by a cluster administrator and can be used by any Pod in the cluster that has permission to access it. A PV can be backed by various types of storage, such as local disks, network-attached storage (NAS), or cloud storage.

* A Persistent Volume Claim is a request for storage by a Pod. A PVC is created by a developer or user and specifies the amount of storage needed and any other requirements, such as access mode and storage class. A PVC can be used by a Pod to request storage from a PV that matches the PVC's requirements.

When a Pod requests storage from a PVC, Kubernetes matches the PVC to a PV that meets the PVC's requirements. If a matching PV is found, Kubernetes binds the PVC to the PV, allowing the Pod to use the storage. If no matching PV is found, Kubernetes can dynamically provision a new PV that matches the PVC's requirements.

**PVCs specify the amount of storage needed and any other requirements, and PVs provide the actual storage resource. Kubernetes matches PVCs to PVs based on their requirements and binds them together to provide storage to Pods.**

After a Persistent Volume (PV) is used by a Pod, the PV remains available for reuse by other Pods or can be released and deleted.

#  When a Pod is deleted, the Kubernetes control plane automatically deletes any associated Persistent Volume Claims (PVCs) and releases the PVs that were bound to the PVCs. If the PV is no longer needed, it can be deleted by the cluster administrator.

However, if the PV is still needed by other Pods, it can be reused by creating a new PVC that requests the same storage resource. Kubernetes will match the new PVC to the existing PV and bind them together, allowing the new Pod to use the same storage resource.

It's important to note that the behavior of PVs after usage by Pods depends on the reclaim policy of the PV. The reclaim policy determines what happens to the PV after it's released by the PVC. There are three reclaim policies:

**1. Retain: The PV is not deleted and must be manually reclaimed by the cluster administrator.**

**2. Delete: The PV is deleted and the underlying storage resource is also deleted.**

**3. Recycle: The PV is deleted and the underlying storage resource is reset to its initial state, ready to be used by another Pod.**

## Create Persistent Volume Yaml
```
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-log
spec:
  capacity:
    storage: 100Mi
  accessModes:
    - ReadWriteMany
  hostPath:
    path: /pv/log
  persistentVolumeReclaimPolicy: Retain
```
In this example, the Persistent Volume is named **"pv-log" and has a storage capacity of 100Mi**. The access mode is set to **ReadWriteMany**, which allows multiple Pods to read and write to the volume simultaneously. The Host Path is set to **"/pv/log"**, which is the path on the host where the volume is located. The **reclaim policy is set to Retain**, which means that the volume will not be deleted automatically when it's released.