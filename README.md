# AWS Cost Optimization & Resource Audit

##  Project Overview

This project demonstrates a practical approach to **AWS cost optimization, resource auditing, utilization analysis, and safe infrastructure cleanup**.

The project uses **AWS CLI and Terraform** to inspect AWS resources, identify potentially unnecessary infrastructure, verify resource usage, and document the cleanup process.

The main goal is to understand how cloud engineers can reduce unnecessary AWS costs through regular resource visibility and controlled cleanup.

---

## Objectives

* Audit AWS resources using AWS CLI
* Identify unused or unnecessary resources
* Check NAT Gateway utilization using CloudWatch metrics
* Identify stopped EC2 instances
* Review Elastic IP allocations
* Check EBS volumes
* Check Load Balancers
* Review VPC endpoints
* Understand VPC and subnet dependencies
* Use Terraform for infrastructure validation
* Document the AWS cleanup process
* Follow safe cloud cost-management practices

---

## Technologies Used

| Technology  | Purpose                            |
| ----------- | ---------------------------------- |
| AWS CLI     | Resource auditing and cleanup      |
| Amazon EC2  | Compute resource auditing          |
| Amazon VPC  | Network infrastructure analysis    |
| NAT Gateway | Cost and utilization analysis      |
| Elastic IP  | Public IPv4 resource review        |
| CloudWatch  | NAT Gateway utilization monitoring |
| Terraform   | Infrastructure as Code validation  |
| Git         | Version control                    |
| GitHub      | Project repository                 |

---

## AWS Resources Audited

The following resources were reviewed during the project:

* EC2 Instances
* NAT Gateways
* Elastic IP Addresses
* EBS Volumes
* Load Balancers
* VPC Endpoints
* Subnets
* VPCs
* Network Interfaces
* Security-related VPC components

---

## Cost Optimization Activities

### EC2

Stopped EC2 instances were identified and terminated when they were no longer required.

### NAT Gateways

Five NAT Gateways were identified.

CloudWatch metrics were checked using:

* `BytesInFromSource`
* `BytesOutToDestination`

The checked seven-day period showed zero traffic for the identified NAT Gateways.

The unused NAT Gateways were subsequently deleted.

### Elastic IP Addresses

Elastic IP allocations associated with the NAT Gateway resources were reviewed during the cleanup process.

### EBS Volumes

EBS volumes were checked using AWS CLI.

No remaining EBS volumes were returned during the final check.

### Load Balancers

Elastic Load Balancers were checked using AWS CLI.

No remaining Load Balancers were returned during the final check.

### VPC Endpoints

VPC endpoints were reviewed to identify unnecessary network resources.

---

## 🏗️ Terraform

Terraform was used to validate the infrastructure configuration.

Commands used:

```bash
terraform init
terraform fmt
terraform validate
terraform plan
```

Terraform validation completed successfully.

The Terraform plan did not propose creating or modifying AWS infrastructure.

The project intentionally avoids running `terraform apply` because the objective is cost analysis and safe infrastructure management rather than creating additional chargeable resources.

---

## Project Structure

```text
aws-cost-optimization/
│
├── README.md
├── .gitignore
│
├── reports/
│   ├── resource-audit.md
│   ├── cost-analysis.md
│   ├── terraform-analysis.md
│   └── cleanup-report.md
│
└── terraform/
    ├── main.tf
    ├── variables.tf
    ├── outputs.tf
    └── .terraform.lock.hcl
```

The `.terraform/` directory is generated locally by Terraform and is excluded from Git.

---

## Reports

Detailed project documentation is available in the `reports/` directory.

### Resource Audit

Documents the AWS resources identified during the audit.

### Cost Analysis

Documents the resources that can contribute to AWS costs and the cost-optimization approach.

### Terraform Analysis

Documents the Terraform configuration and validation process.

### Cleanup Report

Documents the AWS resource cleanup activities and verification steps.

---

## Safe AWS Cost Management

A key lesson from this project is that **AWS CLI itself does not generate infrastructure charges**.

Charges come from AWS resources and their usage.

Examples of resources that can generate charges include:

* Running EC2 instances
* NAT Gateways
* Elastic IP/public IPv4 resources
* Load Balancers
* RDS databases
* Certain VPC endpoints
* Other AWS services depending on usage

Therefore, regular resource auditing is important for preventing unexpected AWS costs.

---

## Key Learnings

Through this project, I learned how to:

* Audit AWS resources using AWS CLI
* Analyze NAT Gateway utilization
* Identify unused EC2 instances
* Understand AWS networking resources
* Safely remove unnecessary resources
* Understand VPC dependencies
* Use Terraform for infrastructure validation
* Use `terraform plan` before making infrastructure changes
* Manage Terraform files with Git
* Prevent `.terraform/` provider files from being committed
* Document cloud cost-optimization activities

---

## Author

**Parimila Sreenivasulu**

AWS Cloud / Cloud Support Engineering Learner

GitHub: `parimalasreenivasulu`

---

## Conclusion

This project demonstrates a practical **AWS cost optimization and resource auditing workflow**.

The project focuses on:

**Visibility → Utilization Analysis → Dependency Checking → Safe Cleanup → Verification → Documentation**

Effective cloud cost optimization is not only about deleting resources. It requires understanding resource usage, identifying dependencies, evaluating potential costs, and performing cleanup carefully.
