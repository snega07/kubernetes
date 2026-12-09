Create private key
``` bash
openssl genrsa -out developer-user.key 2048
```
Certificate Signing Request(CSR Creation)
``` bash
openssl req -new `
  -key developer-user.key `
  -out developer-user.csr `
  -subj "/CN=developer-user/O=developers"

openssl req -in developer-user.csr -noout -subject
```
encoded the csr
``` bash
cat developer.csr | base64 -w 0
```

generated CSR request and approved in control plane by ADMIN
Get the cert in base64 encoded format and deconded in local
``` bash
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: developer-csr
spec:
  request: <BASE64_ENCODED_CSR>
  signerName: kubernetes.io/kube-apiserver-client
  expirationSeconds: 31536000
  usages:
    - digital signature
    - key encipherment
    - client auth
kubectl apply -f developer-csr.yaml
kubectl get csr
kubectl get csr developer-csr \
  -o jsonpath='{.status.certificate}' | base64 -d > developer.crt
kubectl certificate approve developer-csr
```
Verify

``` bash
openssl x509 -in developer.crt -text -noout
openssl x509 -in developer.crt -noout -subject
```

Created kube config context in local.

``` bash
kubectl config set-cluster my-cluster \
  --server=https://<API_SERVER>:6443 \
  --certificate-authority=ca.crt \
  --embed-certs=true \
  --kubeconfig=developer-kubeconfig

kubectl config set-credentials developer \
  --client-certificate=developer.crt \
  --client-key=developer-user.key \
  --embed-certs=true \
  --kubeconfig=developer-kubeconfig

kubectl config set-context developer-context \
  --cluster=my-cluster \
  --user=developer \
  --kubeconfig=developer-kubeconfig

kubectl config use-context developer-context \
  --kubeconfig=developer-kubeconfig

```

Create Role and role binding

``` bash

apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: developer-role
  namespace: dev
rules:
  - apiGroups: [""]
    resources: ["pods", "services", "configmaps"]
    verbs: ["get", "list", "watch", "create", "update", "patch", "delete"]


apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: developer-binding
  namespace: dev
subjects:
  - kind: User
    name: developer
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: developer-role
  apiGroup: rbac.authorization.k8s.io


kubectl apply -f developer-role.yaml
kubectl apply -f developer-rolebinding.yaml

```

Since the api-server.crt container only the control plane node private IP in SAN list. 

Connection from local failed with below error. Api server crt must be regenerated

Hp@DESKTOP-0L0EMT8 MINGW64 /e/Devops/handson/worked-on/k8s/kubectl-kubeconfig
$ kubectl get pods
E1202 21:44:02.869038   20720 memcache.go:265] "Unhandled Error" err="couldn't get current server API group list: Get \"https://15.252.122.235:6443/api?timeout=32s\": tls: failed to verify certificate: x509: certificate is valid for 10.96.0.1, 172.31.8.224, not 15.252.122.235"
E1202 21:44:02.973897   20720 memcache.go:265] "Unhandled Error" err="couldn't get current server API group list: Get \"https://15.252.122.235:6443/api?timeout=32s\": tls: failed to verify certificate: x509: certificate is valid for 10.96.0.1, 172.31.8.224, not 15.252.122.235"
E1202 21:44:03.080938   20720 memcache.go:265] "Unhandled Error" err="couldn't get current server API group list: Get \"https://15.252.122.235:6443/api?timeout=32s\": tls: failed to verify certificate: x509: certificate is valid for 10.96.0.1, 172.31.8.224, not 15.252.122.235"
E1202 21:44:03.176658   20720 memcache.go:265] "Unhandled Error" err="couldn't get current server API group list: Get \"https://15.252.122.235:6443/api?timeout=32s\": tls: failed to verify certificate: x509: certificate is valid for 10.96.0.1, 172.31.8.224, not 15.252.122.235"
E1202 21:44:03.273968   20720 memcache.go:265] "Unhandled Error" err="couldn't get current server API group list: Get \"https://15.252.122.235:6443/api?timeout=32s\": tls: failed to verify certificate: x509: certificate is valid for 10.96.0.1, 172.31.8.224, not 15.252.122.235"
Unable to connect to the server: tls: failed to verify certificate: x509: certificate is valid for 10.96.0.1, 172.31.8.224, not 15.252.122.235
