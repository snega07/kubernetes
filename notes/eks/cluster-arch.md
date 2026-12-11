In eks Control plane node is taken care my AWS.

For worker node: We can decide on below

**Auto-mode:** AWS manages EC2 node provisioning, node autoscaling, node lifecycle, networking, load balancing and storage capabilities. 
**Managed node group:** AWS manages EC2 worker-node group provisioning, lifecycle, replacement and managed updates. You configure autoscaling separately and manage additional add-ons such as CSI drivers when required.
**Self-managed:** You manage end-to-end worker-node provisioning, configuration, joining the cluster, scaling, patching and upgrades.
**Fargate:** AWS provisions serverless compute for eligible Pods on demand. No EC2 worker nodes to manage.
**Karpenter:** You configure dynamic EC2 node provisioning and autoscaling using NodePool and EC2NodeClass. Karpenter selects suitable EC2 instances based on pending Pod requirements.
**Hybrid:** You use your own on-premises or edge infrastructure as EKS worker nodes. AWS manages the control plane; you manage the hybrid infrastructure and node lifecycle.

### AWS managed node group setup:

**Creating Managed EKS cluster:**

``` bash

eksctl create cluster \
  --name eks-dev-cluster \
  --region ap-south-1 \
  --nodegroup-name managed-ng \
  --node-type m7i-flex.large \
  --nodes 2 \
  --nodes-min 1 \
  --nodes-max 3

```
**OIDC IAM role for SA**

For IRSA(IAM role for service account to access EBS volume or for our application pod to communicate to other aws services)
Create IAM OIDC provider for our cluster as OIDC issuer:

https://docs.aws.amazon.com/eks/latest/userguide/enable-iam-roles-for-service-accounts.html

cluster_name=eks-dev-cluster

**Install Helm**

https://helm.sh/docs/intro/install/
``` bash
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4
chmod 700 get_helm.sh
./get_helm.sh
```

**ALB Controller for Ingress setup**

1) Create Service account for ALB controller to interect with ALB.

``` bash
eksctl create iamserviceaccount \
    --cluster eks-dev-cluster \
    --namespace kube-system \
    --name aws-load-balancer-controller \
    --role-name AmazonEKSLoadBalancerControllerRole \
    --attach-policy-arn arn:aws:iam::209113728656:policy/AWSLoadBalancerControllerIAMPolicy \
    --override-existing-serviceaccounts \
    --region ap-south-1 \
    --approve
```
2) install Helm repo of alb controller.

https://docs.aws.amazon.com/eks/latest/userguide/lbc-helm.html

**EBS CSI Driver for PV/PVC storageclass**
https://github.com/iam-veeramalla/three-tier-architecture-demo/blob/master/EKS/05-ebs-csi-driver.md
Create SA:

``` bash

eksctl create iamserviceaccount \
    --name ebs-csi-controller-sa \
    --namespace kube-system \
    --region ap-south-1 \
    --cluster eks-dev-cluster \
    --role-name AmazonEKS_EBS_CSI_DriverRole \
    --role-only \ # --role-only will restrict sa from creation
    --attach-policy-arn arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy \
    --approve

Create SA and annotate with the IAM role:

aws iam get-role   --role-name AmazonEKS_EBS_CSI_DriverRole   --query 'Role.Arn'   --output text

kubectl create serviceaccount ebs-csi-controller-sa   -n kube-system

Annotate:

kubectl annotate serviceaccount ebs-csi-controller-sa   -n kube-system   eks.amazonaws.com/role-arn=arn:aws:iam::209113728656:role/AmazonEKS_EBS_CSI_DriverRole

```

Create add-on

``` bash
eksctl create addon --name aws-ebs-csi-driver --cluster eks-dev-cluster --service-account-role-arn arn:aws:iam::209113728656:role/AmazonEKS_EBS_CSI_DriverRole --force
```

### Running worker node component on separate nodes:

**DaemonSet**
aws-node -> act as CNI plugin implementation to allocate VPC IP address for pods.
csi-node -> Hanlde volume operation on individual node.
kube-proxy -> Helps to implement service networking on nodes. To re-write IPtable rules map clusterIP to backend podIp. Watches apiserver for pod endpointslice.

NAME                   DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR              AGE
aws-node               2         2         2       2            2           <none>                     43m
ebs-csi-node           2         2         2       2            2           kubernetes.io/os=linux     13m
ebs-csi-node-windows   0         0         0       0            0           kubernetes.io/os=windows   13m
kube-proxy             2         2         2       2            2           <none>                     43m

**Deployment:**

ubuntu@ip-172-31-5-61:~$ kubectl get deployment -n kube-system
lB-controller-> Hep to provision alb in ingress resource is created
coredns-> Will translate internal service dns to clusterIp.
CSI controller-> Helps to provision required volume
Metric server-> pulls cpu and memory metrics from nodes.
NAME                           READY   UP-TO-DATE   AVAILABLE   AGE
aws-load-balancer-controller   2/2     2            2           37m
coredns                        2/2     2            2           53m
ebs-csi-controller             2/2     2            2           23m
metrics-server                 2/2     2            2           48m

**Create additional nodes:**

eksctl create nodegroup \
  --cluster eks-dev-cluster \
  --region ap-south-1 \
  --name system-ng \
  --node-type t3.small \
  --nodes 2 \
  --nodes-min 2 \
  --nodes-max 3 \
  --node-labels workload=system

**Add selector to deployment:**(if affinity and nodeSelector(Hard Constraint) both are present, it act as AND)
nodeSelector = Hard constraint.

requiredDuringSchedulingIgnoredDuringExecution = Hard constraint.

preferredDuringSchedulingIgnoredDuringExecution = Soft constraint.

Removing a node label does not automatically evict an already-running Pod, even when using nodeSelector.

``` bash
kubectl edit deployment ebs-csi-controller -n kube-system

spec:
  template:
    spec:
      nodeSelector:
        workload: system

```