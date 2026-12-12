# CloudCafé – Static Website Hosting on Amazon S3

## Project Overview

CloudCafé is a static café website hosted using Amazon S3 static website hosting. The project demonstrates secure access management, versioning, lifecycle management, access logging, transfer acceleration and backup operations.

## Student Details

- **Name:** Utkarsh Chauhan
- **Roll Number:** 2402900100323
- **Project:** P1 – CloudCafé
- **AWS Region:** ap-south-1 (Mumbai) 

## GitHub Repository

[CloudCafé AWS Project](https://github.com/utkarsh12321/aws-cloudcafe-s3-website-2402900100323)

## Live Website

[Visit CloudCafé](http://cloudcafe-site-2402900100323.s3-website.ap-south-1.amazonaws.com)

## AWS Services Used

1. Amazon S3 – Static website hosting.
2. AWS IAM – Developer permissions and access control.
3. Amazon S3 Versioning – File recovery.
4. Amazon S3 Lifecycle – Storage transitions and expiration.
5. Amazon S3 Server Access Logging – Request monitoring.
6. Amazon S3 Transfer Acceleration – Transfer optimization.

## S3 Buckets

| Bucket | Purpose |
|---|---|
| cloudcafe-site-2402900100323 | Hosts the website |
| cloudcafe-logs-2402900100323 | Stores access logs |
| cloudcafe-backup-2402900100323 | Stores backup files |

## Features Implemented

- Static website hosting.
- Public read-only access to website objects.
- Custom error page.
- SSE-S3 default encryption.
- S3 bucket versioning and restoration.
- Lifecycle transitions and expiration.
- Server access logging.
- IAM developer with restricted permissions.
- MFA configuration.
- S3 Transfer Acceleration.
- Separate backup bucket.

## IAM Security

The developer account is intended to upload website files to the website bucket while being denied unauthorized EC2 operations.

For AWS Academy Learner Lab, IAM user creation is restricted by the environment. The intended permissions are documented, and the restriction is demonstrated with a screenshot.

## Architecture



## Screenshots

All project implementation screenshots are available in the `P1 ss/` folder.

## Well-Architected Framework

See [Well-Architected Documentation](docs/well-architected.md).

## Repository Structure

```text
aws-cloudcafe-s3-website-ROLLNO/
│
├── website/
│   ├── index.html
│   ├── style.css
│   └── error.html
│
├── iac/
│   ├── bucket-policy.json
│   └── iam-policy-cafe-dev.json
│
├── docs/
│   ├── architecture.png
│   └── well-architected.md
│
├── screenshots/
│
└── README.md
```

## Conclusion

CloudCafé demonstrates how to host a static website using Amazon S3 while applying AWS security, reliability, performance, cost optimization and operational management practices.
