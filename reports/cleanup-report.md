# AWS Resource Cleanup Report

## 1. Objective

The objective of this cleanup activity was to identify unused AWS resources and remove resources that could generate unnecessary costs.

The cleanup was performed using AWS CLI commands to inspect AWS resources before deleting them.

## 2. EC2 Instances

The following EC2 instances were identified as stopped and were terminated:

* `i-04fa745c6c970b542`
* `i-0d4767e541fb2a496`
* `i-0adc19ca71875c8b6`
* `i-024f71d21152244e0`

After termination, the instances were verified using `describe-instances`.

Status:

**Terminated**

## 3. NAT Gateways

Five NAT Gateways were identified.

CloudWatch metrics were checked for:

* `BytesInFromSource`
* `BytesOutToDestination`

The metrics showed `0.0` bytes during the checked period.

The five NAT Gateways were then deleted.

Status:

**Deleted**

## 4. Elastic IP Addresses

Elastic IP addresses associated with the NAT Gateways were checked during the cleanup process.

The addresses were reviewed to prevent unnecessary public IPv4-related charges.

Status:

**Reviewed**

## 5. VPC Endpoints

VPC endpoints were checked using AWS CLI.

An S3 Gateway VPC endpoint was identified during the audit.

Gateway endpoints for Amazon S3 do not have the same hourly endpoint charge model as interface endpoints, but unused resources were reviewed as part of the cleanup.

Status:

**Reviewed/Removed where no longer required**

## 6. Network Interfaces

Network interfaces were inspected using:

```bash
aws ec2 describe-network-interfaces
```

The interfaces associated with the NAT Gateways and terminated EC2 instances were identified during the cleanup.

Status:

**Reviewed**

## 7. EBS Volumes

EBS volumes were checked using:

```bash
aws ec2 describe-volumes
```

No remaining volumes were returned by the command.

Status:

**No remaining volumes found**

## 8. Load Balancers

Elastic Load Balancers were checked using:

```bash
aws elbv2 describe-load-balancers
```

No Load Balancers were returned by the command.

Status:

**No remaining Load Balancers found**

## 9. VPCs and Subnets

The AWS environment was inspected for VPCs and subnets.

The VPC itself is not a chargeable resource simply for existing. However, unused VPC resources were reviewed to identify dependencies and chargeable resources such as NAT Gateways.

Several custom VPCs were identified during the audit.

Status:

**Reviewed**

## 10. Terraform Verification

Terraform was also used to verify the infrastructure configuration.

Commands executed:

```bash
terraform fmt
terraform validate
terraform plan
```

Terraform validation completed successfully.

The plan showed only an output value change:

```text
aws_region = "us-east-1"
```

No AWS infrastructure resources were planned for creation or modification.

## 11. Cost Optimization Result

The cleanup removed or reviewed resources that could potentially generate unnecessary AWS costs.

Important resources removed during the cleanup included:

* EC2 instances
* NAT Gateways
* Associated network resources
* Unused infrastructure components

The cleanup demonstrates the importance of regularly auditing AWS resources before they generate unnecessary costs.

## 12. Lessons Learned

Through this activity, the following AWS cost-management practices were learned:

* Check resource utilization before deletion.
* Use CloudWatch metrics to verify NAT Gateway usage.
* Terminate unused EC2 instances.
* Review Elastic IP allocations.
* Check Load Balancers.
* Check EBS volumes.
* Review VPC endpoints.
* Understand dependencies before deleting VPC resources.
* Use Terraform plan before applying infrastructure changes.
* Use AWS CLI for repeatable resource audits.

## Conclusion

The AWS cost optimization activity successfully demonstrated a practical workflow for identifying unused resources, checking their utilization, safely cleaning up infrastructure, and verifying the environment afterward.

The project also demonstrates that cloud cost optimization is not simply about deleting resources. It requires visibility, utilization analysis, dependency checking, and careful validation before performing cleanup.
