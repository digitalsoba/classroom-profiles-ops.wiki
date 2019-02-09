# Infrastructure
Hosted in AWS. Terraform is used to provision these resources. Ansible playbooks are used for configuration management. Some resources can't be 

## Terraform resource creation order
Verify there's an s3 backend configured before running any Terraform code. 
* IAM
* VPC
* S3
* RDS
* Spot instance
