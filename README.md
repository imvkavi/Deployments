# Deployments
Repo for managing deployments to EKS

# Check prerequisites
Our deployment workflow uses OIDC for aws authentication so make sure cluster uses access configuration as EKS API and ConfigMap
console navigation : cluster -> access -> access conguration

create required namespace using cli 

and then configure IAM access entry (from EKS cluster --> access)
1. choose the role which our workflow uses
2. add clusteradmin policy
3. create access entry

# Addons
  Podidentity agent
  Metrics server 

# ArgoCD installation

1. create argocd capabality from aws console
   cluster --> capabilities --> create argocd

2. configure gitops repo from argocd UI
3. configre cluster using Argocd CLI
   ArgoCD CLI:
   curl -sSL -o argocd https://github.com/argoproj/argo-cd/releases/download/v3.6.7/argocd-linux-amd64

   sudo install -m 555 argocd /usr/local/bin/argocd
   rm argocd
   argocd version --client

4. for EKS managed Argocd we need to configure access tokens for cli access
5. generate token from argocd UI
   settings -> account -> tokens
6. configure access credentials using

   export ARGOCD_SERVER="podwatch-argocd-ecd0c1dc-887762371865.eks-capabilities.us-east-1.amazonaws.com"

   export ARGOCD_AUTH_TOKEN="<YOUR_GENERATED_TOKEN>"

   export ARGOCD_OPTS="--grpc-web" 
7. register cluster using argocd CLI
   argocd cluster add <ARN> \
  --aws-cluster-name <ARN> \
  --name podwatch \
  --project default 

8. # must check RBAC permissions
   add cluster admin policy for argocd assumed role (from cluster --> access)
   
