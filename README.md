# AFT – Global Customizations

## Overview
This repository contains Terraform configurations executed by **AWS Account Factory for Terraform (AFT)** to apply **global and organization-wide infrastructure and governance controls** across all AWS accounts managed under AWS Control Tower.

## Purpose
- Enforce global security, governance, and compliance standards
- Configure services that must be consistent across all accounts
- Maintain organization-level infrastructure using Terraform
- Enable fully automated deployments through the AFT pipeline

## What This Repository Manages
- AWS CloudTrail (organization trails)
- AWS Config (organization rules and recorders)
- IAM Identity Center (SSO baseline configuration)
- AWS Organizations policies (SCPs)
- Centralized logging and monitoring setup
- Security and compliance guardrails

## Execution Flow
1. Code changes are pushed to this repository
2. The AFT pipeline detects the update
3. Terraform plan is generated automatically
4. Terraform apply is executed by AFT
5. Global configurations are applied across all target accounts

## Repository Structure
- main.tf        → Core global resource definitions
- variables.tf   → Input variables for global configuration
- outputs.tf     → Exported outputs
- providers.tf   → AWS provider configuration
- versions.tf    → Terraform version constraints
- README.md      → Repository documentation

## Prerequisites
- AWS Control Tower must be enabled
- AWS Account Factory for Terraform (AFT) must be deployed
- Organization-level IAM permissions must be available
- Terraform version must match `versions.tf`

## Deployment Guidelines
- All changes are deployed **only through the AFT pipeline**
- Manual Terraform execution is **not recommended**
- All changes must be reviewed via Pull Requests before merging to `main`

## Rollback Strategy
- Revert the Git commit to a known stable version
- AFT pipeline will automatically reapply the previous configuration

## Best Practices
- Keep global resources minimal and organization-focused
- Avoid account-specific resources in this repository
- Use reusable modules from the `aft-modules` repository
- Always test changes in a non-production environment first

## Ownership & Responsibility
- DevOps / Cloud Platform Team
- Security & Governance Team

## Notes
This repository is **critical** to organization-wide stability.  
Changes must be carefully reviewed to avoid impacting all AWS accounts.
