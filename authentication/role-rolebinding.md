After creating the private key and raising csr for the user and got cert and setted kubeconfig context


**Create Role:** with proper verbs for the resources that u want the user to access

``` bash
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: developer-role
  namespace: robot-shop

rules:
  # Core resources
  - apiGroups: [""]
    resources:
      - pods
      - services
      - configmaps
      - secrets
      - persistentvolumeclaims
    verbs:
      - get
      - list
      - watch
      - create
      - update
      - patch
      - delete

  # Deployments, StatefulSets, ReplicaSets
  - apiGroups: ["apps"]
    resources:
      - deployments
      - statefulsets
      - replicasets
    verbs:
      - get
      - list
      - watch
      - create
      - update
      - patch
      - delete

  # Pod logs
  - apiGroups: [""]
    resources:
      - pods/log
    verbs:
      - get

```

**Rolebinding:** Bind the created role to the user the user must match the CN name of the cert

apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding

metadata:
  name: developer-rolebinding
  namespace: robot-shop

subjects:
  - kind: User
    name: developer-user
    apiGroup: rbac.authorization.k8s.io

roleRef:
  kind: Role
  name: developer-role
  apiGroup: rbac.authorization.k8s.io

### Check access:
``` bash
ubuntu@ip-172-31-1-244:~$ kubectl auth can-i create pods -n robot-shop
yes
ubuntu@ip-172-31-1-244:~$ 
```


### **Kubernetes RBAC verbs – Quick reference**

| Verb               | Purpose                                               | Example command                                 |
| ------------------ | ----------------------------------------------------- | ----------------------------------------------- |
| `get`              | Retrieve a specific resource                          | `kubectl get pod nginx`                         |
| `list`             | Retrieve multiple resources                           | `kubectl get pods`                              |
| `watch`            | Monitor resource changes continuously                 | `kubectl get pods -w`                           |
| `create`           | Create a new resource                                 | `kubectl create deployment nginx --image=nginx` |
| `update`           | Replace/update an existing resource                   | `kubectl replace -f deployment.yaml`            |
| `patch`            | Modify specific fields of a resource                  | `kubectl patch deployment nginx -p '...'`       |
| `delete`           | Delete an individual resource                         | `kubectl delete pod nginx`                      |
| `deletecollection` | Delete multiple resources through collection deletion | `kubectl delete pods --all`                     |

### **Kubernetes subresources and permissions**

| Subresource         | Purpose                            | API group | Common verb              |
| ------------------- | ---------------------------------- | --------- | ------------------------ |
| `pods/log`          | Read container logs                | `""`      | `get`                    |
| `pods/exec`         | Execute commands inside containers | `""`      | `create`                 |
| `pods/attach`       | Attach to running containers       | `""`      | `create`                 |
| `pods/portforward`  | Forward local ports to Pods        | `""`      | `create`                 |
| `deployments/scale` | Scale Deployments                  | `apps`    | `get`, `update`, `patch` |
| `pods/status`       | Access Pod status subresource      | `""`      | `get`, `patch`, `update` |

### **Common RBAC permission profiles**

| User type              | Typical verbs                                   | Access                          |
| ---------------------- | ----------------------------------------------- | ------------------------------- |
| Monitoring user        | get, list, watch                                | Read-only monitoring            |
| Developer              | get, list, watch, create, update, patch, delete | Application workload management |
| Platform administrator | Broad permissions as required                   | Cluster administration          |

**Remember:**

- `get`, `list`, `watch` → Read operations.
- `create`, `update`, `patch`, `delete` → Write operations.
- `deletecollection` → Bulk deletion.

These permissions are assigned per resource and API group in Kubernetes RBAC.