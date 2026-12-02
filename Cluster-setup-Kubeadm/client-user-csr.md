Create private key and csr for the private key in local
encoded the csr
generated CSR request and approved in control plane by ADMIN
Get the crt in base64 encoded format and deconded in local
Created kube config context in local.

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
