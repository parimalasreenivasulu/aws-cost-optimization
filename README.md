# AWS Cost Optimization & Resource Cleanup

## Project Overview

This project demonstrates a practical approach to identifying and removing unnecessary AWS resources that may contribute to ongoing cloud costs.

The project uses **AWS CLI and Amazon CloudWatch** to audit AWS infrastructure, analyze resource usage, identify unused resources, and safely clean up unnecessary infrastructure.

The goal was to apply real-world **AWS cost optimization and cloud resource management practices** while maintaining a safe and systematic cleanup process.

---

## Objectives

* Identify AWS resources that may generate unnecessary costs.
* Audit EC2 and networking resources using AWS CLI.
* Analyze NAT Gateway utilization using Amazon CloudWatch.
* Identify unused or inactive infrastructure.
* Safely remove unnecessary chargeable resources.
* Verify the AWS environment after cleanup.
* Document the cost optimization process for future reference.

---

## AWS Services & Tools Used

| Service / Tool         | Purpose                                   |
| ---------------------- | ----------------------------------------- |
| AWS CLI                | Resource discovery and cleanup            |
| Amazon EC2             | Instance inventory and cleanup            |
| Amazon EBS             | Storage verification                      |
| Amazon VPC             | Network resource auditing                 |
| NAT Gateway            | Cost and utilization analysis             |
| Elastic IP             | Public IPv4 resource investigation        |
| Amazon CloudWatch      | NAT Gateway traffic analysis              |
| Route Tables           | NAT Gateway dependency analysis           |
| VPC Endpoints          | Endpoint investigation                    |
| Elastic Load Balancing | Load balancer verification                |
| Git & GitHub           | Project documentation and version control |

---

## Resource Discovery

AWS CLI was used to identify existing infrastructure before performing any cleanup.

Resources investigated included:

* EC2 instances
* EBS volumes
* NAT Gateways
* Elastic IP addresses
* Network Interfaces
* VPCs
* Subnets
* Route Tables
* Load Balancers
* VPC Endpoints

This helped create an inventory of existing AWS infrastructure before making changes.

---

## NAT Gateway Cost Analysis

During the investigation, **5 NAT Gateways** were identified.

CloudWatch metrics were used to analyze NAT Gateway traffic.

Metrics analyzed:

* `BytesInFromSource`
* `BytesOutToDestination`

The observed metrics showed **0 bytes of traffic** for the NAT Gateways during the analyzed period.

Example analysis:

```text
NAT Gateway: nat-0e538e86c2c146bc0

BytesInFromSource:      0 bytes
BytesOutToDestination:  0 bytes
```

The same analysis was performed for the identified NAT Gateways.

### Finding

The NAT Gateways were not showing useful traffic during the observation period and were associated with older/practice infrastructure.

Because NAT Gateways can generate ongoing AWS charges, they were identified as a significant cost-optimization opportunity.

---

## Cost Optimization Actions

The following cleanup actions were performed.

### EC2

Four previously stopped EC2 instances were identified and terminated after confirming they were no longer required.

```text
bastion
bastion-host
AWS-End-to-End-CI-CD-EC2
demo-vpc
```

### EBS

EBS volumes were checked after EC2 cleanup.

Result:

```text
No remaining EBS volumes were returned by the audit command.
```

### NAT Gateways

Five NAT Gateways were identified and deleted after the utilization analysis.

```text
5 NAT Gateways
        ↓
CloudWatch analysis
        ↓
0 observed traffic
        ↓
Confirmed unused practice infrastructure
        ↓
NAT Gateways deleted
```

### Elastic IP Addresses

Elastic IP allocations associated with the NAT Gateway infrastructure were investigated as part of the cleanup process.

### Networking

The following networking resources were investigated:

* VPCs
* Subnets
* Route Tables
* Network Interfaces
* VPC Endpoints

Dependencies were checked before deleting networking resources.

---

## Before vs After

### Before Optimization

```text
4 stopped EC2 instances
5 NAT Gateways
Multiple associated network resources
Unused practice infrastructure
```

### After Optimization

```text
EC2 instances → Terminated
NAT Gateways → Deleted
EBS volumes → Verified
Networking → Audited and cleaned where appropriate
```

The cleanup reduced unnecessary AWS infrastructure and removed major potential sources of ongoing AWS charges.

---

## Key AWS Cost Optimization Lessons

### 1. Stopped EC2 instances are not the same as terminated instances

Stopping an EC2 instance does not necessarily eliminate all associated costs because attached resources such as EBS storage can remain.

### 2. NAT Gateways require special attention

NAT Gateways can incur hourly charges and data-processing charges.

Therefore, unused NAT Gateways should be identified and removed when they are no longer required.

### 3. CloudWatch helps validate utilization

Instead of deleting resources blindly, CloudWatch metrics can be used to understand whether infrastructure is actually processing traffic.

### 4. AWS CLI is useful for auditing

AWS CLI makes it possible to quickly inventory resources across an AWS environment.

### 5. VPC resources are not all chargeable

Resources such as VPCs, subnets, route tables, security groups, and network ACLs generally do not have direct hourly charges.

However, resources inside the VPC—such as NAT Gateways, EC2 instances, load balancers, and certain endpoints—can generate costs.

---

## Safe Cleanup Strategy

The project followed a dependency-aware cleanup process:

```text
1. Inventory resources
        ↓
2. Identify potentially unused resources
        ↓
3. Analyze utilization
        ↓
4. Check dependencies
        ↓
5. Remove chargeable resources
        ↓
6. Verify deletion
        ↓
7. Re-check the environment
```

This approach reduces the risk of accidentally deleting resources that are still required.

---

## Commands Practiced

Examples of AWS CLI commands used during the project:

```bash
aws ec2 describe-instances
```

```bash
aws ec2 describe-volumes
```

```bash
aws ec2 describe-nat-gateways
```

```bash
aws ec2 describe-addresses
```

```bash
aws ec2 describe-network-interfaces
```

```bash
aws ec2 describe-route-tables
```

```bash
aws ec2 describe-subnets
```

```bash
aws ec2 describe-vpcs
```

```bash
aws elbv2 describe-load-balancers
```

```bash
aws ec2 describe-vpc-endpoints
```

CloudWatch was also used to retrieve NAT Gateway utilization metrics.

---

## Skills Demonstrated

This project demonstrates practical experience with:

* AWS CLI
* EC2 resource management
* VPC networking
* NAT Gateway analysis
* Elastic IP management
* CloudWatch monitoring
* AWS resource inventory
* Cost optimization
* Dependency-aware resource cleanup
* Git and GitHub

---

##  Future Improvements

Future versions of this project could include:

* AWS Cost Explorer integration
* AWS Budgets and cost alerts
* Automated unused-resource detection
* Lambda-based cleanup automation
* Terraform-based infrastructure management
* Scheduled cost reports
* Automated resource tagging
* Cost dashboards

These features are **future improvements and are not part of the current implementation**.

---

## Conclusion

This project provided hands-on experience in **AWS infrastructure auditing and cost optimization**.

By using AWS CLI and CloudWatch, unused infrastructure was identified, analyzed, and safely removed.

The most significant finding was the identification of **five NAT Gateways with zero observed traffic during the analyzed period**, followed by their cleanup.

The project demonstrates that effective cloud cost optimization is not only about reducing resources—it also requires **resource visibility, utilization analysis, dependency checking, and safe cleanup procedures**.

---

##  Author

**Parimila Sreenivasulu**

AWS Cloud / Cloud Support Engineering Learner

GitHub:
https://github.com/parimalasreenivasulu
