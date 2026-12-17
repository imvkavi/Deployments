# Deployments
Repo for managing deployments to EKS

# Check prerequisites
Our deployment workflow uses OIDC for aws authentication so make sure cluster uses access configuration as EKS API and ConfigMap
console navigation : cluster -> access -> access conguration

create required namespace using cli 

and then configure IAM access entry
1. choose the role which our workflow uses
2. add clusteradmin policy
3. create access entry
