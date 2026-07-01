# AWS Bedrock Blog Generator

A serverless blog generation application built using **Amazon Bedrock**, **AWS Lambda**, and **Amazon S3**. The application generates blogs based on a user-provided topic using the Meta Llama model and stores the generated output in an S3 bucket.

---

## Project Description

This project demonstrates how to invoke an Amazon Bedrock foundation model from an AWS Lambda function using the Boto3 SDK.

The Lambda function:

- Receives a blog topic through an API request.
- Sends the prompt to Amazon Bedrock.
- Generates blog content using the Meta Llama model.
- Saves the generated blog as a text file in an Amazon S3 bucket.
- Returns a success response to the client.

---

## Workflow

```
User Request
      │
      ▼
AWS Lambda
      │
      ▼
Amazon Bedrock
(Meta Llama Model)
      │
      ▼
Generated Blog
      │
      ▼
Amazon S3 Bucket
```

---

## Code Explanation

### 1. Import Required Libraries

The application uses:

- `boto3` to interact with AWS services.
- `botocore.config` to configure timeout and retry settings.
- `json` for request and response processing.
- `datetime` to generate unique file names.

---

### 2. Blog Generation Function

```python
blog_creation_using_cloud(blogTopic)
```

This function:

- Creates a prompt using the user-provided blog topic.
- Builds the request body containing:
  - Prompt
  - Maximum generation length
  - Temperature
  - Top-p value
- Invokes the Meta Llama model using Amazon Bedrock Runtime.
- Reads the generated response.
- Extracts the generated blog text.
- Returns the generated blog.

---

### 3. Save Blog to Amazon S3

```python
save_blog_details_s3()
```

This function:

- Creates an Amazon S3 client.
- Uploads the generated blog as a text file.
- Stores the file inside the specified S3 bucket.
- Prints a success or error message.

---

### 4. Lambda Handler

```python
lambda_handler(event, context)
```

The Lambda handler:

- Reads the incoming API request.
- Extracts the blog topic.
- Calls the blog generation function.
- Generates a unique filename using the current timestamp.
- Stores the generated blog in Amazon S3.
- Returns a success response.

---

## AWS Services Used

- Amazon Bedrock
- AWS Lambda
- Amazon S3
- IAM

---

## Model Used

```
meta.llama3-2-1b-instruct-v1:0
```

---

## Request Format

```json
{
    "blog_topic": "Artificial Intelligence"
}
```

---

## Sample Response

```json
{
    "statusCode": 200,
    "body": "Blog generation is completed"
}
```

---

## S3 Output

The generated blog is stored as:

```
blog-output/HHMMSS.txt
```

Example:

```
blog-output/104530.txt
```

---

## Error Handling

The application includes exception handling for:

- Amazon Bedrock invocation errors
- Amazon S3 upload errors

If an error occurs, an appropriate message is printed to the logs.

---

## Learning Outcomes

This project demonstrates:

- Invoking Amazon Bedrock models using Boto3
- Creating AWS Lambda functions
- Prompt engineering basics
- Uploading objects to Amazon S3
- Processing JSON requests and responses
- Implementing exception handling in Python

---

## Author

**Parveej Kokatanoor**

GitHub: https://github.com/parveejik123-debug