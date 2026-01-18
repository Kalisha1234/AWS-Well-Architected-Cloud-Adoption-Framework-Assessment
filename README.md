# AWS Well-Architected & Cloud Adoption Framework Assessment

Assessment and architectural redesign of a two-tier web application migration to AWS, evaluated against AWS Well-Architected Framework pillars and Cloud Adoption Framework perspectives.

## Overview

This project documents a comprehensive cloud readiness assessment for migrating a two-tier web application to AWS. It includes gap analysis, architectural improvements, and alignment with AWS best practices.

## Contents

- **WAF Assessment**: Evaluation across all 5 pillars (Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization)
- **CAF Readiness Summary**: Analysis of 6 perspectives (Business, People, Governance, Platform, Security, Operations)
- **Improved Architecture Design**: Production-ready, multi-AZ architecture with high availability and security
- **Reflection**: Key learnings and insights from the assessment process

## Architecture Highlights

- Multi-AZ deployment for high availability
- Auto Scaling Groups for dynamic scalability
- Application Load Balancer for traffic distribution
- Amazon RDS Multi-AZ for database resilience
- Security Groups with least-privilege access
- Infrastructure as Code using AWS CloudFormation
- Monitoring and auditing with CloudWatch and CloudTrail

## Key AWS Services

**Compute & Networking**: VPC, ALB, Auto Scaling, NAT Gateway  
**Database**: Amazon RDS Multi-AZ  
**Security**: IAM, Security Groups, AWS WAF, AWS Shield, GuardDuty  
**Operations**: CloudFormation, CloudWatch, CloudTrail, Systems Manager  
**Governance**: AWS Organizations, AWS Config, Cost Explorer

## Files

- `aws_waf_caf_assessment.md` - Complete assessment report and architecture documentation

## Purpose

This assessment demonstrates cloud architecture best practices and readiness evaluation for enterprise workload migration to AWS.
