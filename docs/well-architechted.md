# AWS Well-Architected Framework – CloudCafé

## 1. Security
- Enabled MFA for administrator and developer accounts.
- Used IAM policies to restrict developer permissions.
- Allowed public read access only for website objects.
- Kept the logs and backup buckets private.
- Used SSE-S3 default encryption.

## 2. Reliability
- Enabled S3 bucket versioning to restore previous website files.
- Created a separate backup bucket.
- Enabled server access logging to monitor requests.

## 3. Performance Efficiency
- Enabled S3 Transfer Acceleration to support faster file transfers.
- Used Amazon S3 static website hosting without managing servers.

## 4. Cost Optimization
- Created an AWS monthly budget of $3.
- Configured lifecycle transitions to Standard-IA and Glacier Flexible Retrieval.
- Used serverless static website hosting instead of maintaining an EC2 server.

## 5. Operational Excellence
- Stored website source code and infrastructure policies in GitHub.
- Maintained screenshots and architecture documentation.
- Used S3 access logs to monitor website activity.

## 6. Sustainability
- Used serverless S3 hosting instead of running a continuously active web server.
- Configured lifecycle management to move eligible older files into archival storage.
- Avoided maintaining unnecessary compute resources.
