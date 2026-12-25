# AWS Infrastructure Provisioning Using Terraform

## 1. Project Overview

This project demonstrates Infrastructure as Code (IaC) using Terraform to provision AWS infrastructure through HCL configuration. Terraform is used to automate the creation of networking and compute resources instead of creating them manually through the AWS Management Console. An S3 bucket is configured as a remote backend for storing Terraform state, with versioning and native state locking enabled.

The following diagram provides a conceptual overview of how Terraform
provisions and manages AWS infrastructure using Infrastructure as Code (IaC).

![Terraform AWS Architecture](<AWS Terraform Infrastructure Workflow.png>)

## 2. Technologies Used

- AWS
- Terraform
- HCL
- EC2
- VPC
- S3
- Linux
- MobaXterm

## 3. Implementation Steps

### Step 1: Log in to AWS

1. Open the AWS Management Console.
2. Log in using AWS account credentials.
3. Select any region say Mumbai region (`ap-south-1`).

### Step 2: Create EC2 Workstation

1. Navigate to EC2 → Instances.
2. Select the required OS (say Ubuntu) and other specifications as per requirements.
3. Select an appropriate instance type, such as `t3.micro`.
4. Configure an EC2 Key Pair.
5. Allow SSH access from your IP address.
6. Launch the instance.

This EC2 instance will be used as the Terraform workstation.

### Step 3: Connect Using MobaXterm

1. Open MobaXterm.
2. Create a new SSH session.
3. Enter the EC2 public IP address.
4. Give the username.
5. Select the corresponding `.pem` private key.
6. Connect to the Linux instance.

### Step 4: Install Terraform

Go to Offcial Terraform website (https://developer.hashicorp.com/terraform/install) & copy the command for Ubuntu OS
Execute the following commands after launching the instance

```bash
wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install terraform

```

Verify the installation:

```bash
terraform -version
```

### Step 5: Configure AWS Permissions

1. Create an IAM role for EC2.
2. Attach the required AWS permissions to the role.
3. Associate the IAM role with the Terraform workstation.
4. Verify AWS identity:

```bash
aws sts get-caller-identity
```

### Step 6: Create S3 Backend Bucket

1. Navigate to Amazon S3.
2. Create a globally unique bucket.
3. Select the Mumbai region.
4. Enable bucket versioning.
5. Keep Block Public Access enabled.
6. Keep default encryption enabled.

This bucket will store the Terraform state file and support native state locking.

### Step 7: Create Terraform Configuration

1. Create a project directory on the Linux workstation.
2. Navigate into the directory.
3. Create a `main.tf` file.
4. Define the AWS provider and S3 backend.
5. Declare input variables.
6. Define the AWS resources.
7. Configure output variables.

The configuration includes VPC, public and private subnets, Internet Gateway, route table, route table association, Security Group and EC2 instance.

### Step 8: Initialize and Validate Terraform

Execute:

```bash
terraform init
terraform fmt
terraform validate
```

- `init` initializes Terraform and configures the backend.
- `fmt` formats the configuration.
- `validate` checks configuration validity.

### Step 9: Generate Execution Plan

Execute:

```bash
terraform plan
```

Review the proposed infrastructure changes before applying them.

### Step 10: Provision AWS Resources

Execute:

```bash
terraform apply
```

Review the execution plan and enter `yes` to confirm.

Terraform provisions the resources defined in `main.tf`.

### Step 11: Verify Resources

Use the AWS Management Console to verify the created VPC, subnets, Internet Gateway, route table, Security Group and EC2 instance.

To view Terraform outputs:

```bash
terraform output
```

To list resources tracked in Terraform state:

```bash
terraform state list
```

### Step 12: Destroy Resources

After verification, remove the resources managed by the Terraform configuration:

```bash
terraform destroy
```

Confirm the operation when prompted.

The separately created Terraform workstation and S3 backend bucket are not deleted by this command.

## 4. Terraform Commands Summary

| Command | Purpose |
|---|---|
| `terraform init` | Initialize Terraform |
| `terraform fmt` | Format configuration |
| `terraform validate` | Validate configuration |
| `terraform plan` | Generate execution plan |
| `terraform apply` | Provision infrastructure |
| `terraform output` | Display resource outputs |
| `terraform state list` | List managed resources |
| `terraform destroy` | Delete managed infrastructure |

## 5. Project Structure

```text
terraform-aws-infrastructure/
│
├── main.tf
├── README.md
└── .gitignore
```

## 6. Key Learnings

- Infrastructure as Code using Terraform.
- AWS resource provisioning through HCL.
- Terraform input and output variables.
- AWS networking and compute resource configuration.
- S3 remote state management.
- State versioning and native state locking.
- Terraform initialization, planning, deployment and cleanup.

## 7. Important Notes

The project defines eight AWS resource instances. The S3 backend bucket and Terraform workstation are created separately.