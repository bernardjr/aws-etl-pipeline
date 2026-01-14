# AWS ETL Pipeline - Orders Data Lake

![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Lambda](https://img.shields.io/badge/AWS_Lambda-FF9900?style=for-the-badge&logo=awslambda&logoColor=white)

A serverless ETL (Extract, Transform, Load) pipeline built with AWS services that processes order data from JSON files and creates a scalable data lake for analytics.

## Overview

This project demonstrates how to build a cloud-native ETL pipeline using AWS Lambda to automatically process incoming order data. The pipeline extracts data from JSON files, transforms it into a structured format, and loads it into a data lake architecture for downstream analytics and reporting.

## Architecture

```
┌─────────────────┐      ┌─────────────────┐      ┌─────────────────┐
│                 │      │                 │      │                 │
│   S3 Bucket     │─────▶│  AWS Lambda     │─────▶│   Data Lake     │
│  (Raw JSON)     │      │  (ETL Process)  │      │  (Processed)    │
│                 │      │                 │      │                 │
└─────────────────┘      └─────────────────┘      └─────────────────┘
        │                        │                        │
        │                        │                        │
        ▼                        ▼                        ▼
   orders_etl.json         Transform &              Query with
                           Validate Data            Athena/Glue
```

## Features

- **Serverless Architecture**: Fully managed with AWS Lambda, no servers to maintain
- **Event-Driven Processing**: Automatically triggered when new JSON files are uploaded
- **Scalable**: Handles varying workloads with automatic scaling
- **Cost-Effective**: Pay only for what you use with Lambda's pricing model
- **Data Lake Integration**: Structured data storage for analytics and BI tools

## AWS Services Used

| Service | Purpose |
|---------|---------|
| **Amazon S3** | Storage for raw JSON files and processed data lake |
| **AWS Lambda** | Serverless compute for ETL processing |
| **Amazon CloudWatch** | Monitoring and logging |
| **AWS IAM** | Security and access management |
| **Amazon Athena** (Optional) | Query processed data using SQL |
| **AWS Glue** (Optional) | Data catalog and additional ETL capabilities |

## Project Structure

```
AWS-ETL-Pipeline/
├── lambda_function.py    # Main Lambda function with ETL logic
├── orders_etl.json       # Sample orders data for testing
└── README.md             # Project documentation
```

## Prerequisites

Before deploying this pipeline, ensure you have:

- An AWS Account with appropriate permissions
- AWS CLI configured with your credentials
- Python 3.8+ installed locally (for testing)
- Basic understanding of AWS Lambda and S3

## Setup & Deployment

### 1. Create S3 Buckets

Create two S3 buckets: one for raw data input and one for the processed data lake.

```bash
# Create raw data bucket
aws s3 mb s3://your-raw-orders-bucket

# Create data lake bucket
aws s3 mb s3://your-orders-data-lake
```

### 2. Create IAM Role for Lambda

Create an IAM role with the following permissions:
- `AmazonS3ReadOnlyAccess` (for reading raw data)
- `AmazonS3FullAccess` (for writing to data lake)
- `AWSLambdaBasicExecutionRole` (for CloudWatch logs)

### 3. Deploy Lambda Function

```bash
# Package the Lambda function
zip lambda_function.zip lambda_function.py

# Create the Lambda function
aws lambda create-function \
  --function-name OrdersETLPipeline \
  --runtime python3.9 \
  --role arn:aws:iam::YOUR_ACCOUNT_ID:role/YOUR_LAMBDA_ROLE \
  --handler lambda_function.lambda_handler \
  --zip-file fileb://lambda_function.zip \
  --timeout 300 \
  --memory-size 256
```

### 4. Configure S3 Event Trigger

Set up an S3 event notification to trigger the Lambda function when new JSON files are uploaded:

```bash
aws s3api put-bucket-notification-configuration \
  --bucket your-raw-orders-bucket \
  --notification-configuration '{
    "LambdaFunctionConfigurations": [{
      "LambdaFunctionArn": "arn:aws:lambda:REGION:ACCOUNT_ID:function:OrdersETLPipeline",
      "Events": ["s3:ObjectCreated:*"],
      "Filter": {
        "Key": {
          "FilterRules": [{
            "Name": "suffix",
            "Value": ".json"
          }]
        }
      }
    }]
  }'
```

## Usage

### Processing Orders

1. Upload your orders JSON file to the raw data S3 bucket:

```bash
aws s3 cp orders_etl.json s3://your-raw-orders-bucket/
```

2. The Lambda function will automatically trigger and process the data

3. Check the data lake bucket for processed output:

```bash
aws s3 ls s3://your-orders-data-lake/
```

### Sample Data Format

The pipeline expects JSON data in the following format (`orders_etl.json`):

```json
{
  "orders": [
    {
      "order_id": "ORD001",
      "customer_id": "CUST001",
      "order_date": "2024-01-15",
      "total_amount": 150.00,
      "items": [
        {
          "product_id": "PROD001",
          "quantity": 2,
          "price": 75.00
        }
      ]
    }
  ]
}
```

## Data Flow

1. **Extract**: Raw JSON files are uploaded to the source S3 bucket
2. **Transform**: Lambda function parses, validates, and transforms the data
3. **Load**: Processed data is written to the data lake in an optimized format

## Monitoring

Monitor your pipeline using AWS CloudWatch:

```bash
# View Lambda function logs
aws logs tail /aws/lambda/OrdersETLPipeline --follow

# Check Lambda invocation metrics
aws cloudwatch get-metric-statistics \
  --namespace AWS/Lambda \
  --metric-name Invocations \
  --dimensions Name=FunctionName,Value=OrdersETLPipeline \
  --start-time $(date -d '1 hour ago' -u +%Y-%m-%dT%H:%M:%SZ) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%SZ) \
  --period 300 \
  --statistics Sum
```

## Cost Optimization Tips

- Use S3 Intelligent-Tiering for the data lake bucket
- Set appropriate Lambda memory and timeout values
- Implement data lifecycle policies for older data
- Use S3 batch operations for large-scale processing

---

**Built using AWS Serverless Technologies**
