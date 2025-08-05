#  AWS Comprehend Text Analysis Pipeline

This project automates the deployment of an **AI-driven text sentiment analysis pipeline** using **AWS Comprehend, Lambda, DynamoDB, S3, CloudFormation, and GitLab CI/CD**.  
It is designed to be deployed on-demand, run security scans, process text files for sentiment (Positive, Negative, Neutral, Mixed), store results, and then tear down resources to minimize cost.

---

##  Features
- **Automated Deployment with GitLab CI/CD**
  - CloudFormation templates for infrastructure provisioning.
  - Secure deployment to a dedicated S3 bucket.
  - Automated cleanup to keep AWS costs low.
- **AI-Driven Sentiment Analysis**
  - Uses AWS Comprehend to analyze text and detect sentiment.
  - Supports dynamic testing with multiple text inputs.
- **Security-First Approach**
  - Encrypted S3 buckets.
  - Encrypted DynamoDB table using AWS KMS.
  - Lambda IAM Role with least privilege.
  - Security scans using `cfn-lint`, `checkov`, and `bandit`.
- **On-Demand Teardown**
  - Manual cleanup job to remove all resources.
  - Auto-delete of failed stacks to ensure a clean environment.
- **Dynamic Testing**
  - Automated test cases for positive, negative, and neutral sentiment analysis.
  - Results stored in DynamoDB.

---


##  Architecture

<img width="999" height="999" alt="architecture-diagram" src="https://github.com/user-attachments/assets/4465a380-b93c-4a61-b23b-66267a8bd795" />

1. **GitLab CI/CD** – Packages Lambda, scans for security issues, and deploys CloudFormation.
2. **S3 Bucket** – Stores text files for sentiment analysis.
3. **AWS Lambda** – Processes files, calls Comprehend, and writes results to DynamoDB.
4. **AWS Comprehend (AI)** – Analyzes text sentiment.
5. **DynamoDB** – Stores analyzed sentiment results securely.
6. **Dead Letter Queue (DLQ)** – Captures failed Lambda events.
7. **Security Scans** – Ensures compliance before deployment.

---

##  Tech Stack
- **AWS**: Lambda, S3, DynamoDB, Comprehend, KMS, CloudFormation
- **CI/CD**: GitLab Pipelines
- **Security Tools**: `cfn-lint`, `checkov`, `bandit`
- **Language**: Python 3.9+
- **Infrastructure**: CloudFormation
