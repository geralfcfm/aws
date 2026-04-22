# 🏥 Clinical Data Lakehouse & AI Architecture Summary

## 🎯 The Business Goal
To securely store the medical records of 20k patients across 5 clinic branches, comply with strict data privacy regulations (like HIPAA/GDPR), and use historical data to train an AI model that automatically recommends the next necessary lab test to drive new appointment bookings.

---

## 🗺️ The Architecture Flow (Layer by Layer)

### 1. Data Ingestion & Storage Layer (The Lakehouse)
* Format Used: Apache Parquet (Highly compressed, columnar format optimized for analytics).
* AWS Service: Amazon S3
* Design Pattern: "Medallion Architecture" with physical separation for compliance:
  * Raw Bucket: Stores standard clinical data (results, lab_tests, doctors, analysts).
  * Secure-PII Bucket: Strictly isolates sensitive data (patients table containing names, emails, phones).
  * Curated Bucket: Stores processed datasets (like the flattened Machine Learning feature set).

### 2. Data Catalog & Analytics Layer
* AWS Service: AWS Glue Catalog
  * Acts as the central metadata dictionary. It maps the raw S3 files into queryable SQL tables (e.g., clinical_lakehouse.patients).
* AWS Service: Amazon Athena
  * A serverless SQL query engine.
  * Use Case: Used by Data Analysts to run business intelligence queries (e.g., "Average test results per branch") and used to perform feature engineering (CREATE TABLE AS SELECT) to prepare data for Machine Learning.

### 3. Security & Regulatory Compliance Layer (Crucial for Healthcare)
* AWS Service: AWS Lake Formation
  * Provides fine-grained access control over the data lake, overriding standard IAM S3 permissions.
  * Column-Level Security: We created a "Data Cell Filter" (mask_patient_pii) that hides Name, Email, and Phone columns from researchers, allowing them to only see Age and Sex for analytics.
  * Row-Level Security: We created branch-specific filters (e.g., branch_north_only) so branch managers can only query their own patients' results, preventing cross-branch data leaks.
* AWS Service: AWS CloudTrail & CloudWatch
  * Provides an immutable audit log. Tracks exactly which IAM Role accessed whose patient record and when, satisfying regulatory audit requirements.

### 4. Machine Learning & AI Layer (Prescriptive Analytics)
* AWS Service: Amazon SageMaker
  * Algorithm: XGBoost (Built-in SageMaker container).
  * Model Type: Multi-Class Classification (multi:softmax).
  * Training: A Python script triggered a SageMaker Training Job, which spun up a temporary cloud server (ml.m4.xlarge), downloaded the anonymized Athena data, trained the model to find clinical patterns, saved the model.tar.gz artifact to S3, and shut itself down.
  * Inference: Deployed as a Real-Time Endpoint to generate live predictions (e.g., "Given a 55-year-old male with a previous abnormal Glucose result, the highest probability next step is Test ID 173").

### 5. Activation & Re-identification Layer (Driving Bookings)
* AWS Service: Amazon DynamoDB
  * A fast NoSQL database used to store the output of the ML model (e.g., Patient ID: 42 -> Recommended Test: 173).
* AWS Service: AWS Lambda (with AWS Data Wrangler)
  * The "Secure Bridge". This is a serverless function with a highly restricted IAM Role. It reads the recommendation from DynamoDB, securely queries Athena to retrieve the patient's actual Name and Email, and maps Test 173 to "Lipid Panel".
* AWS Service: Amazon SES (Simple Email Service) / Amazon EventBridge
  * EventBridge triggers the Lambda function every Monday morning. The Lambda formats a personalized message and uses SES to email the patient a booking link.

---

## 🛠️ Summary of Tools & Libraries Used

| Tool / Library | Role in Architecture |
| :--- | :--- |
| Python faker & pandas | Generated the 500-patient synthetic mock dataset to safely test the architecture. |
| AWS CLI | Used for Infrastructure-as-Code (IaC) to create S3 buckets, configure encryption, and apply Lake Formation permissions. |
| Amazon S3 | The foundational storage hard drive of the Lakehouse. |
| AWS Glue | The "Table of Contents" making S3 files readable by SQL. |
| Amazon Athena | The engine used to write SQL to query S3 directly. |
| AWS Lake Formation | The Security Guard enforcing Column/Row-level masking. |
| Amazon SageMaker SDK | The Python library (boto3 and sagemaker) used to remotely orchestrate cloud ML training and deploy API endpoints. |
| AWS IAM | Identity and Access Management (creating the SageMaker Execution Role). |
| AWS Lambda & SES | The automation logic to re-attach PII and send emails. |

### The "Why" Behind This Architecture:
By strictly separating PII storage (S3) from analytical processing (Athena/SageMaker) and only bringing them back together at the very last microsecond inside an ephemeral function (Lambda), you achieve the "Holy Grail" of clinical data: Maximum Business Value (Automated Revenue via AI) with Minimum Security Risk.
