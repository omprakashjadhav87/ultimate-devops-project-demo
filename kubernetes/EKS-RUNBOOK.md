
## 9. Files Changed In This Project

### Terraform (eks-install/)
- backend config file
  Change: Added S3 bucket and DynamoDB table for state locking
  Why: State must be stored remotely with locking, not on laptop
- variables file (VPC module)
  Change: availability_zones reduced from 3 to 2
  ["us-east-1a", "us-east-1b"]
  Why: Fix for CreateSubnet InvalidParameterValue error
- EKS module config
  Change: Fixed cluster creation error and re-applied
  Why: Cluster creation was failing on first apply

### Kubernetes (kubernetes/)
- serviceaccount.yaml
  Change: No change, applied as-is
  Why: Already present in repo, only needed to apply first
- frontendproxy/svc.yaml
  Change: type changed ClusterIP to LoadBalancer, then
  back to ClusterIP after Ingress setup
  Why: First to test direct LB access, later Ingress
  creates the ALB so service LB is not needed
- frontendproxy/ingress.yaml
  Change: Removed host: example.com
  Why: Page was not opening with that host. Without host,
  ALB accepts requests on its DNS name directly
- iam_policy.json
  Change: Downloaded for ALB controller policy, then deleted
  Why: One-time use file, not needed in repo

### Root
- EKS-RUNBOOK.md
  Change: New file created
  Why: Document all errors, fixes, and file changes
