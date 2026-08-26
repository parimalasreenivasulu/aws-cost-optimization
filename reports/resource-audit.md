# AWS Cost Optimization — Resource Audit Report

## 1. Objective

The objective of this audit was to identify unused or potentially chargeable AWS resources, analyze their utilization, and safely clean up resources that were no longer required.

The audit was performed using the AWS CLI in the `us-east-1` region.

---

## 2. EC2 Instance Audit

The following EC2 instances were identified during the audit:

| Instance              | Type     | Status  | Name                     |
| --------------------- | -------- | ------- | ------------------------ |
| `i-04fa745c6c970b542` | t3.micro | Stopped | bastion                  |
| `i-0d4767e541fb2a496` | t3.micro | Stopped | bastion-host             |
| `i-0adc19ca71875c8b6` | t2.micro | Stopped | AWS-End-to-End-CI-CD-EC2 |
| `i-024f71d21152244e0` | t3.micro | Stopped | demo-vpc                 |

### Action

The instances were no longer required for the completed practice projects, so they were terminated.

### Result

All four instances reached the `terminated` state.

---

## 3. EBS Volume Audit

The EC2 environment initially contained four 8-GB EBS volumes attached to the instances.

After EC2 termination, the following command was used for verification:

```bash
aws ec2 describe-volumes \
  --query 'Volumes[].[VolumeId,State,Size,Attachments[0].InstanceId]' \
  --output table \
  --no-cli-pager
```

### Result

No volumes were returned.

This confirmed that there were no remaining EBS volumes from those terminated instances.

---

## 4. NAT Gateway Audit

Five NAT Gateways were identified:

* `nat-0ecff51e34ba66b58`
* `nat-03002434e80b25f5e`
* `nat-0e538e86c2c146bc0`
* `nat-0ade12ffe6a186345`
* `nat-008a5e37d5348eae0`

NAT Gateways were considered a high-priority cost-optimization target because they can generate hourly and data-processing charges.

---

## 5. NAT Gateway Utilization Analysis

CloudWatch metrics were checked for:

* `BytesInFromSource`
* `BytesOutToDestination`

The analysis covered the period from **19 August 2026 to 26 August 2026**.

All five NAT Gateways reported:

```text
BytesInFromSource  = 0.0
BytesOutToDestination = 0.0
```

### Finding

The NAT Gateways had no observed traffic during the analyzed period.

Therefore, keeping these unused NAT Gateways would provide no benefit while potentially generating unnecessary AWS costs.

---

## 6. NAT Gateway Cleanup

The five unused NAT Gateways were deleted using the AWS CLI.

Example:

```bash
aws ec2 delete-nat-gateway \
  --nat-gateway-id nat-0ecff51e34ba66b58
```

The same cleanup procedure was performed for all five NAT Gateways.

### Verification

The NAT Gateway states were checked after deletion.

Final state:

```text
nat-0ecff51e34ba66b58  deleted
nat-0e538e86c2c146bc0  deleted
nat-03002434e80b25f5e  deleted
nat-0ade12ffe6a186345  deleted
nat-008a5e37d5348eae0  deleted
```

---

## 7. Elastic IP Audit

The NAT Gateways were associated with Elastic IP addresses.

These Elastic IP allocations were reviewed as part of the cleanup process.

The associated chargeable resources were removed after the NAT Gateway cleanup.

---

## 8. VPC and Subnet Audit

Multiple VPCs and subnets were identified during the audit.

Custom VPCs were reviewed for:

* EC2 dependencies
* NAT Gateways
* Route tables
* Network interfaces
* VPC endpoints
* Subnets
* Internet Gateways

The audit showed that the VPC itself was not the primary cost concern.

The main cost risks were associated with resources such as NAT Gateways, EC2 instances, Elastic IPs, and load balancers.

---

## 9. VPC Endpoint Audit

One S3 Gateway VPC Endpoint was identified:

```text
vpce-0c7259ea0f8b94e65
```

Service:

```text
com.amazonaws.us-east-1.s3
```

Endpoint type:

```text
Gateway
```

S3 Gateway Endpoints generally do not have the same hourly endpoint charges associated with interface endpoints.

The endpoint was reviewed as part of the overall resource cleanup.

---

## 10. Load Balancer Audit

Application and Network Load Balancers were checked using:

```bash
aws elbv2 describe-load-balancers \
  --query 'LoadBalancers[].[LoadBalancerName,Type,State.Code,VpcId,Scheme]' \
  --output table \
  --no-cli-pager
```

No load balancer resources were returned during the audit.

---

## 11. RDS Audit

RDS was not included in the project because it was not used in the environment.

The RDS service was therefore intentionally excluded from the cleanup analysis.

---

## 12. Key Findings

| Resource            | Finding                                        | Action                              |
| ------------------- | ---------------------------------------------- | ----------------------------------- |
| EC2                 | Four stopped instances were no longer required | Terminated                          |
| EBS                 | No remaining volumes after cleanup             | Verified                            |
| NAT Gateway         | Five gateways had zero observed traffic        | Deleted                             |
| Elastic IP          | Associated with unused NAT resources           | Cleaned up                          |
| Load Balancer       | None identified                                | No action required                  |
| RDS                 | Not used in project                            | Excluded                            |
| VPC                 | Custom VPCs reviewed                           | Cleanup performed where appropriate |
| S3 Gateway Endpoint | Gateway endpoint identified                    | Reviewed                            |

---

## 13. Cost Optimization Principles Demonstrated

This project demonstrates several practical cloud cost-optimization principles:

1. **Resource visibility** — identify what resources exist before making changes.
2. **Utilization analysis** — check CloudWatch metrics before deleting resources.
3. **Dependency analysis** — identify relationships between VPCs, subnets, NAT Gateways, ENIs, and route tables.
4. **Safe cleanup** — terminate and delete unused resources systematically.
5. **Verification** — confirm that resources were actually removed after cleanup.
6. **Avoid unnecessary infrastructure** — do not create resources simply for testing when they can generate charges.

---

## 14. Conclusion

The AWS environment was audited using AWS CLI and CloudWatch.

The most significant cost-optimization finding was the presence of five unused NAT Gateways with zero observed network traffic during the analysis period.

The unused EC2 instances and NAT Gateways were safely removed, and the environment was verified after cleanup.

This demonstrates a practical approach to AWS cost optimization based on **visibility, utilization analysis, dependency checking, controlled cleanup, and post-cleanup verification**.

## Author

**Parimila Sreenivasulu**

AWS Cloud / Cloud Support Engineering Learner

GitHub:
https://github.com/parimalasreenivasulu
