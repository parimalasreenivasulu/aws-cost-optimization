# AWS Cost Analysis and Optimization Summary

## 1. Project Objective

The objective of this project is to identify unnecessary AWS infrastructure costs, analyze resource utilization, and perform safe cleanup using AWS CLI and CloudWatch.

The analysis focuses on practical AWS Cloud Support and cost-optimization activities.

---

## 2. Cost Optimization Approach

The following process was followed:

1. Discover AWS resources.
2. Identify potentially chargeable resources.
3. Analyze resource utilization.
4. Check dependencies before deletion.
5. Remove unused resources.
6. Verify the cleanup.
7. Document the findings.

---

## 3. High-Priority Cost Resources

The audit identified the following resources as important cost considerations:

| Resource      | Cost Risk                                          | Optimization Action               |
| ------------- | -------------------------------------------------- | --------------------------------- |
| EC2 instances | Running instances can incur compute charges        | Terminated unused instances       |
| NAT Gateway   | Hourly and data-processing charges                 | Deleted unused gateways           |
| Elastic IP    | Charges can apply depending on allocation/usage    | Cleaned up associated allocations |
| Load Balancer | Can incur hourly and usage-based charges           | Audited                           |
| EBS volumes   | Storage charges can continue after instance usage  | Verified after EC2 cleanup        |
| VPC           | VPC itself is generally not a direct hourly charge | Reviewed dependencies             |

---

## 4. NAT Gateway Finding

Five NAT Gateways were discovered during the audit.

CloudWatch metrics were checked for the period from 19 August 2026 to 26 August 2026.

The following metrics were analyzed:

* `BytesInFromSource`
* `BytesOutToDestination`

All five NAT Gateways reported zero observed traffic.

### Finding

The NAT Gateways were not being used during the analyzed period.

### Optimization

The five unused NAT Gateways were deleted.

### Result

The infrastructure no longer contains those five NAT Gateways.

---

## 5. EC2 Optimization

Four stopped EC2 instances were identified.

They were associated with previous practice projects and were no longer required.

### Optimization

The instances were terminated.

### Verification

The EC2 instance states were checked after termination.

All four instances reached:

```text
terminated
```

---

## 6. Storage Verification

EBS volumes were checked after EC2 termination.

The following command was used:

```bash
aws ec2 describe-volumes \
  --query 'Volumes[].[VolumeId,State,Size,Attachments[0].InstanceId]' \
  --output table \
  --no-cli-pager
```

### Result

No volumes were returned.

This confirmed that no remaining EBS volumes were associated with the terminated practice environment.

---

## 7. Dependency Analysis

Before deleting networking resources, dependencies were investigated.

The following AWS resources were checked:

* VPCs
* Subnets
* Route tables
* Network interfaces
* NAT Gateways
* Internet Gateways
* VPC endpoints
* Elastic IP allocations

This prevented resources from being deleted blindly.

---

## 8. Before and After

### Before Optimization

The environment contained:

* 4 stopped EC2 instances
* 5 NAT Gateways
* Associated Elastic IP resources
* Multiple custom VPCs
* Multiple subnets and route tables

### After Optimization

The environment was cleaned up:

* EC2 practice instances → terminated
* NAT Gateways → deleted
* EBS volumes → verified
* Networking dependencies → audited
* Unused resources → removed where appropriate

---

## 9. Important Learning

The key lesson from this project is that AWS cost optimization is not simply about deleting resources.

A professional cloud engineer should:

**Discover → Analyze → Verify → Optimize → Validate**

Resources should be removed only after understanding their purpose and dependencies.

---

## 10. Project Outcome

This project demonstrates practical skills in:

* AWS CLI
* EC2 resource management
* VPC analysis
* NAT Gateway analysis
* CloudWatch metrics
* Elastic IP cleanup
* Dependency analysis
* Safe AWS resource deletion
* Cost optimization
* Technical documentation

---

## 11. Portfolio Value

This project can be presented as an AWS Cloud Support / Cloud Engineering case study demonstrating the ability to investigate infrastructure, identify unnecessary cost exposure, perform controlled cleanup, and document the results.

## Conclusion

The cost optimization exercise successfully identified unused AWS resources and removed major potential sources of unnecessary charges.

The project emphasizes evidence-based optimization rather than simply deleting infrastructure.
