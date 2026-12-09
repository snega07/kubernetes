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

**Install Helm**

https://helm.sh/docs/intro/install/
``` bash
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4
chmod 700 get_helm.sh
./get_helm.sh
```

**ALB Controller for Ingress setup**

1) Create Service account for ALB controller to interect with ALB.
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
    --role-only \
    --attach-policy-arn arn:aws:iam::aws:policy/service-role/AmazonEBSCSIDriverPolicy \
    --approve

```

Create add-on

``` bash
eksctl create addon --name aws-ebs-csi-driver --cluster eks-dev-cluster --service-account-role-arn arn:aws:iam::209113728656:role/AmazonEKS_EBS_CSI_DriverRole --force
```