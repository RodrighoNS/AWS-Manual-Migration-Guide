# AWS Manual Migration Guide: North Virginia (us-east-1) → São Paulo (sa-east-1)

## Overview

This guide provides step-by-step instructions for manually migrating core infrastructure between regions, without using AWS MGN. It covers EC2, RDS Aurora PostgreSQL, Step Functions, DynamoDB, S3, and Secrets Manager/KMS.

> **Note:** This example uses a real-world migration from Northern Virginia (us-east-1) to São Paulo (sa-east-1).

---

## Index

1. [EC2 Migration (Bastion Host, Backend, Frontend)](#1-ec2-migration-bastion-host-backend-frontend)
   - Prepare Source EC2 Instances (us-east-1)
   - Create AMI of Source Instance (us-east-1)
   - Copy AMI to Target Region (us-east-1 → sa-east-1)
   - Launch New EC2 Instances in São Paulo (sa-east-1)
   - Assign Subnets and Security Groups to the new EC2 Instances
   - Validate and Update (sa-east-1)
2. [RDS Aurora PostgreSQL Migration](#2-rds-aurora-postgresql-migration)
   - Prepare Source Database (us-east-1)
   - Create Snapshot of Source Aurora Cluster (us-east-1)
   - Copy Snapshot to Target Region (us-east-1 → sa-east-1)
   - Restore Aurora Cluster from Snapshot in São Paulo (sa-east-1)
   - Validate Database (sa-east-1)
3. [Step Functions Migration](#3-step-functions-migration)
   - Export State Machine Definitions (us-east-1)
   - Deploy Step Functions in São Paulo (sa-east-1)
   - Configure IAM Permissions (sa-east-1)
   - Test Complete Orchestration (sa-east-1)
4. [DynamoDB Migration through S3 Bucket](#4-dynamodb-migration-through-s3-bucket)
   - Purpose
   - S3 bucket creation steps with notes
   - Export Table Data for All Tables (us-east-1)
   - Create Tables in São Paulo (sa-east-1)
   - Import Data to New Tables (sa-east-1)
   - Final Validation
5. [S3 Migration – Buckets and Permissions](#5-s3-migration--buckets-and-permissions)
   - Create Production Buckets
   - Configure Bucket Policies and IAM Roles
   - Enable Versioning (if applicable)
   - Associate VPC Endpoint for Private Access
6. [Secrets Manager / KMS Migration](#6-secrets-manager--kms-migration)
   - Replicate Development Secrets
   - Create KMS Keys for Production Encryption
   - Update References in Services
7. [Final Validation and Cutover](#7-final-validation-and-cutover)

---

## 1. EC2 Migration (Bastion Host, Backend, Frontend)

### - [x] Step 1: Prepare Source EC2 Instances (us-east-1)

- In North Virginia (us-east-1):
  - Document current instance configuration (AMI ID, instance type, attached volumes, security groups, user data).
  - Stop the instance (optional, for consistent snapshot).

### - [x] Step 2: Create AMI of Source Instance (us-east-1)

- In EC2 Console (us-east-1), select the instance → Actions → Image and templates → Create image.
- Name the AMI (e.g., bastion-ami, backend-ami, frontend-ami).
- Wait for AMI creation to complete.

### - [x] Step 3: Copy AMI to Target Region (us-east-1 → sa-east-1)

- In EC2 Console (us-east-1), go to AMIs → select AMI → Actions → Copy AMI.
- Destination region: sa-east-1 (São Paulo).
- Repeat for each instance (Bastion, Backend, Frontend).

### - [x] Step 4: Launch New EC2 Instances in São Paulo (sa-east-1)

- In EC2 Console (sa-east-1), launch new instance from copied AMI.
- Select target instance type:
  - Bastion Host: t3.small
  - Backend/Frontend: t3.medium

### - [x] Step 5: Assign Subnets and Security Groups to the new EC2 Instances

- Bastion Host: Choose a public subnet for SSH access.
- Backend & Frontend: For migration, use a public subnet for access. For production, consider moving to private subnets post-migration.
- RDS Aurora: Use private subnets for database instances.
- Attach security groups (imported/adapted from CSV) to each instance as appropriate.
- Configure storage and user data as needed.

### - [x] Step 6: Validate and Update (sa-east-1)

- In São Paulo (sa-east-1):
  - Assign Elastic IPs if needed.
  - Test SSH/RDP connectivity (Bastion Host).
  - Test application functionality (Backend/Frontend).
  - Update DNS records if required.

---

## 2. RDS Aurora PostgreSQL Migration

### - [x] Step 1: Prepare Source Database (us-east-1)

- In North Virginia (us-east-1):
  - Document current Aurora cluster configuration (instance class, storage, VPC, subnets, security groups).
  - Note: For Aurora Global Database, additional steps are needed for cross-region replication.

### - [x] Step 2: Create Snapshot of Source Aurora Cluster (us-east-1)

- In RDS Console (us-east-1), select the Aurora cluster → Actions → Take snapshot.
- Name the snapshot (e.g., aurora-cluster-snapshot).

### - [x] Step 3: Copy Snapshot to Target Region (us-east-1 → sa-east-1)

- In RDS Console (us-east-1), go to Snapshots → select snapshot → Actions → Copy snapshot.
- Destination region: sa-east-1 (São Paulo).
- Optionally, encrypt the snapshot copy.
- Repeat for each Aurora cluster.

### - [x] Step 4: Restore Aurora Cluster from Snapshot in São Paulo (sa-east-1)

- In RDS Console (sa-east-1), select the copied snapshot → Actions → Restore snapshot.
- Configure instance class, storage, VPC, subnets, security groups as per the original cluster.
- For Aurora Global Database, follow additional steps to add the region as a secondary cluster.

### - [x] Step 5: Validate Database (sa-east-1)

- In São Paulo (sa-east-1):
  - Test database connectivity and performance.
  - Validate data integrity and consistency.
  - Update application configuration to point to the new database instance.

---

## 3. Step Functions Migration

### - [x] Step 1: Export State Machine Definitions (us-east-1)

- In North Virginia (us-east-1):
  - Document current Step Functions state machine configurations (ARN, role, definition).
  - Note: For Express Workflows, additional considerations for execution history and triggers.

### - [x] Step 2: Deploy Step Functions in São Paulo (sa-east-1)

- In AWS Console (sa-east-1), navigate to Step Functions.
- Create a new state machine using the exported definition.
- Configure the IAM role with necessary permissions.

### - [x] Step 3: Configure IAM Permissions (sa-east-1)

- In IAM Console (sa-east-1), review and update permissions for the Step Functions role.
- Ensure access to all required services (e.g., Lambda, SNS, SQS, DynamoDB).

### - [x] Step 4: Test Complete Orchestration (sa-east-1)

- In São Paulo (sa-east-1):
  - Manually trigger the Step Functions execution.
  - Monitor the execution flow and check for errors.
  - Validate the end-to-end functionality of the migrated workflows.

---

## 4. DynamoDB Migration through S3 Bucket

### Purpose

- The S3 bucket is required to store exported data from DynamoDB tables in us-east-1 and to serve as the source for importing data into DynamoDB tables in sa-east-1.

### - [x] Step 1: S3 bucket creation steps with notes

- In AWS Console (us-east-1), navigate to S3.
- Create a new bucket (e.g., dynamodb-export-bucket-us-east-1).
- Configure bucket settings:
  - Block all public access: Enabled
  - Versioning: Enabled (if required)
  - Encryption: AES-256 or AWS-KMS (if required)
- Note: Cross-region replication (CRR) can be configured for automatic data replication to sa-east-1.

### - [x] Step 2: Export Table Data for All Tables (us-east-1)

- In DynamoDB Console (us-east-1), select the table → Export data.
- Choose the export format (e.g., DynamoDB JSON, CSV).
- Select the S3 bucket as the export destination.
- Repeat for all tables in the application.

### - [x] Step 3: Create Tables in São Paulo (sa-east-1)

- In DynamoDB Console (sa-east-1), create new tables with the same schema as in us-east-1.
- Configure provisioned capacity or on-demand scaling as per the original tables.
- Note: Global secondary indexes (GSIs) and local secondary indexes (LSIs) need to be recreated.

### - [x] Step 4: Import Data to New Tables (sa-east-1)

- In DynamoDB Console (sa-east-1), select the table → Import data.
- Choose the import source (e.g., S3 bucket).
- Specify the data format and mapping (if required).
- Repeat for all tables in the application.

### - [x] Step 5: Final Validation

- In São Paulo (sa-east-1):
  - Verify the data integrity and consistency in the new tables.
  - Test application functionality with the new DynamoDB tables.
  - Delete the old tables in us-east-1 if no longer needed.

---

## 5. S3 Migration – Buckets and Permissions

### - [x] Step 1: Create Production Buckets

- In AWS Console (sa-east-1), navigate to S3.
- Create new buckets for production (e.g., myapp-frontend-bucket, myapp-backend-bucket).
- Configure bucket settings:
  - Block all public access: Enabled
  - Versioning: Enabled (if required)
  - Encryption: AES-256 or AWS-KMS (if required)

### - [x] Step 2: Configure Bucket Policies and IAM Roles

- In S3 Console (sa-east-1), select the bucket → Permissions → Bucket policy.
- Add bucket policy to allow access from specific IAM roles or AWS services.
- In IAM Console (sa-east-1), create or update roles with S3 access permissions.

### - [x] Step 3: Enable Versioning (if applicable)

- In S3 Console (sa-east-1), select the bucket → Properties → Bucket versioning.
- Enable versioning to keep multiple variants of an object in the same bucket.

### - [x] Step 4: Associate VPC Endpoint for Private Access

- In VPC Console (sa-east-1), create a new VPC endpoint for S3.
- Configure the endpoint policy to allow access from the specified VPC and IAM roles.

---

## 6. Secrets Manager / KMS Migration

### - [ ] Step 1: Replicate Development Secrets

- In AWS Console (us-east-1), navigate to Secrets Manager.
- Select the secret → Actions → Replicate secret.
- Choose the target region (sa-east-1) and replication settings.

### - [ ] Step 2: Create KMS Keys for Production Encryption

- In KMS Console (sa-east-1), create new customer managed keys (CMKs) for production.
- Configure key policies to allow access from specific IAM roles or AWS services.

### - [ ] Step 3: Update References in Services

- In AWS Console (sa-east-1), update the references to the new secrets and KMS keys in all services (e.g., Lambda, ECS, RDS).

---

## 7. Final Validation and Cutover

### - [x] Step 1: Validate Application Functionality (sa-east-1)

- In São Paulo (sa-east-1):
  - Test all application components (EC2, RDS, Step Functions, DynamoDB, S3, Secrets Manager).
  - Validate data integrity and consistency across services.
  - Check application performance and connectivity.

### - [x] Step 2: Update DNS Records

- In DNS Console (Route 53 or other provider), update the DNS records to point to the new resources in sa-east-1.
- Validate the DNS propagation and accessibility of the application.

### - [x] Step 3: Monitor Application and Resources

- In CloudWatch (sa-east-1), set up monitoring and alarms for all resources.
- Monitor the application performance, error rates, and resource utilization.

---

**Tips for GitHub Markdown:**

- Use `[Section Title](#section-title)` for anchor links in the Index.
- Use triple backticks and specify language for code blocks (e.g., `json`, `bash`).
- Use checkboxes for steps: `- [x]` for done, `- [ ]` for pending.
- Add blank lines between sections and lists for readability.
- Use tables for structured data.
- Use blockquotes for notes and warnings.
