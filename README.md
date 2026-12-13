# AWS Backup, Disaster Recovery and Business Continuity

## Project Overview
This project demonstrates an AWS-based backup and disaster recovery solution designed to improve application availability, data protection, and business continuity.

The application is deployed on Amazon EC2, with shared storage, database services, backup automation, and monitoring.

## AWS Services Used
- **Amazon EC2:** Hosts the web application on two EC2 servers.
- **Amazon EBS:** Provides block storage and volume snapshots.
- **Amazon EFS:** Provides shared file storage across EC2 instances.
- **Amazon S3:** Stores backup files with versioning, encryption, and lifecycle management.
- **Amazon RDS (MySQL):** Provides managed relational database storage.
- **AWS Backup:** Manages backup plans, backup vaults, retention, and recovery.
- **Amazon CloudWatch:** Monitors EC2 performance through alarms.
- **Amazon SNS:** Sends email notifications for configured alarms.

## Architecture Diagram
![AWS Backup and Disaster Recovery Architecture](AWS%20Backup%20Disaster%20Recovery%20Architecture.png)

## Application
The application is deployed on Amazon EC2 using Amazon Linux 2023 and Apache HTTP Server.

Application source code: `index.html`

## Backup and Recovery Implementation
- Created EBS volumes and snapshots.
- Created an Amazon Machine Image (AMI).
- Configured EFS and verified shared-file access from two EC2 servers.
- Created an S3 bucket with versioning, encryption, and lifecycle management.
- Deployed an RDS MySQL database and tested database connectivity.
- Configured AWS Backup plans, backup vaults, retention, and cross-Region copy.
- Performed EC2 and RDS recovery testing.
- Configured CloudWatch alarms and SNS email notifications.

## Monitoring
CloudWatch alarms monitor EC2 CPU utilization. SNS email notifications are configured for alarm alerts.

## Troubleshooting and Testing
The project includes backup and recovery validation, shared-storage verification, database testing, and recovery testing. Detailed evidence and troubleshooting information are included in the project documentation.

## Project Documentation
See [Documentation.pdf](Documentation.pdf) for implementation steps, screenshots, architecture, testing, and results.

## Project Outcome
Successfully implemented a practical AWS backup and disaster recovery environment demonstrating infrastructure deployment, data protection, backup management, recovery testing, and monitoring.

## Author
Hitesh Hari Kolte
