# AWS Infrastructure Provisioning Using Terraform

## Project Overview

This project demonstrates Infrastructure as Code (IaC) using Terraform to provision AWS networking and compute resources.

Instead of manually creating infrastructure through the AWS Management Console, Terraform configuration written in HCL is used to define and manage AWS resources.

## Technologies Used

- AWS
- Terraform
- HCL
- Amazon VPC
- EC2
- S3

## AWS Resources

The Terraform configuration defines the following resources:

1. VPC – Creates an isolated virtual network.
2. Public Subnet – Provides a subnet for resources requiring internet connectivity.
3. Private Subnet – Creates a subnet for internal resources.
4. Internet Gateway – Enables internet connectivity for the public subnet.
5. Route Table – Defines network routing.
6. Route Table Association – Associates the public subnet with its route table.
7. Security Group – Controls inbound and outbound traffic.
8. EC2 Instance – Provisions a virtual machine in the public subnet.

## Remote State Management

An S3 backend is configured to store Terraform state remotely.

- S3 stores the Terraform state file.
- S3 versioning helps retain previous state versions.
- Native S3 state locking helps prevent concurrent state modifications.

The S3 backend bucket must be created before Terraform initialization.

## Project Structure

```text
terraform-aws-infrastructure/
│
├── main.tf
├── README.md
└── .gitignore
```

## Terraform Commands

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

To remove resources managed by this configuration:

```bash
terraform destroy
```

## Important Notes

This repository contains a demonstration Terraform configuration. Example AMI, key pair and SSH CIDR values may need to be replaced with valid environment-specific values before deployment.

The S3 backend bucket is a prerequisite and is not created by this configuration.

No successful AWS deployment or cost savings are claimed by this repository.