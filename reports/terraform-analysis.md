# Terraform Analysis – AWS Cost Optimization

## 1. Objective

Terraform is used in this project to define and manage AWS infrastructure using Infrastructure as Code (IaC).

The purpose of using Terraform in this project is to understand how infrastructure can be reviewed, planned, and managed safely without manually creating unnecessary AWS resources.

## 2. AWS Provider

The project uses the HashiCorp AWS provider with the AWS region:

`us-east-1`

The provider allows Terraform to communicate with AWS services.

## 3. Terraform Files

The Terraform directory contains:

* `main.tf` – Terraform and AWS provider configuration
* `variables.tf` – Input variable definitions
* `outputs.tf` – Output values
* `.terraform.lock.hcl` – Locks provider versions for consistent Terraform operations
* `.terraform/` – Local Terraform provider files; this directory is ignored by Git

## 4. Terraform Commands Used

### Terraform Init

```bash
terraform init
```

Initializes the Terraform working directory and downloads or reuses the required provider.

### Terraform Format

```bash
terraform fmt
```

Formats Terraform configuration files using standard Terraform formatting.

### Terraform Validate

```bash
terraform validate
```

Checks whether the Terraform configuration is syntactically valid and internally consistent.

### Terraform Plan

```bash
terraform plan
```

Shows what Terraform would change in AWS.

In this project, the plan showed:

`No changes. Your infrastructure matches the configuration.`

This means Terraform did not identify any infrastructure changes that needed to be applied.

## 5. Terraform and Cost Control

Terraform can help with AWS cost optimization by making infrastructure changes visible before they are applied.

Using:

```bash
terraform plan
```

allows us to review proposed infrastructure changes before running:

```bash
terraform apply
```

This can help reduce accidental creation of chargeable resources such as:

* EC2 instances
* NAT Gateways
* Load Balancers
* RDS databases
* Elastic IP resources

## 6. Important Safety Practice

For this cost-optimization project, `terraform apply` should not be executed unless the infrastructure and possible AWS charges have been reviewed.

Read-only Terraform commands such as:

```bash
terraform init
terraform fmt
terraform validate
terraform plan
```

do not create AWS infrastructure.

## 7. `.terraform` Directory

The `.terraform/` directory contains locally downloaded Terraform provider files.

It should not be committed to Git because provider binaries can be very large.

The project `.gitignore` therefore excludes:

```text
.terraform/
*.tfstate
*.tfstate.*
.terraform.lock.hcl
```

The provider lock file can be tracked if consistent provider versions are desired.

## 8. Project Outcome

Terraform was successfully initialized and validated.

The Terraform plan confirmed that no infrastructure changes were required.

This demonstrates a safe Infrastructure-as-Code workflow where infrastructure can be reviewed before making changes that could result in AWS costs.

## Conclusion

Terraform provides a structured and repeatable way to manage AWS infrastructure.

For cost optimization, Terraform planning and controlled changes can help identify unnecessary infrastructure and reduce the risk of accidentally creating chargeable AWS resources.
