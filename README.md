# AWS Serverless Task Manager
A serverless task management web application built on AWS. The frontend is hosted on Amazon S3, users sign in through Amazon Cognito, and authenticated requests go through API Gateway to a Lambda function that stores tasks in DynamoDB. There are no servers to manage.


## Architecture
```
Browser ──1. Load app───────────▶ Amazon S3 (static website hosting)
   │
   ├──2. Sign up / sign in──────▶ Amazon Cognito (User Pool) ──▶ returns a JWT ID token
   │
   └──3. REST calls + JWT───────▶ API Gateway (Cognito authorizer)
                                        │
                                        ▼
                                  AWS Lambda (Node.js)
                                        │
                                        ▼
                                  Amazon DynamoDB (TasksTable)
```


## Features
- Email sign-up with a verification code sent by Cognito
- Sign-in using Cognito, which returns a JWT token
- API Gateway rejects requests that do not carry a valid token
- Create and list tasks through a REST API (the backend also supports delete)
- Static frontend served directly from S3


## Repository Structure
```text
├── frontend/index.html
├── backend/lambda/index.mjs
├── iam/
│   ├── lambda-dynamodb-policy.json
│   └── s3-bucket-policy.json
└── docs/images/
```


## Setup Guide
1. **DynamoDB:** create `TasksTable` with partition key `taskId` (String).
2. **Cognito:** create user pool `TaskAppUserPool` with email sign-in and an app client `TaskAppWebClient` without a client secret.
3. **IAM + Lambda:** create role `LambdaDynamoDBRole` (policy in [`iam/`](iam/lambda-DynamoDB-policy.json)), then deploy [`backend/index.mjs`](backend/index.mjs) as function `TaskHandler`.
4. **API Gateway:** create REST API `TaskApi`, add a Cognito authorizer, a `/tasks` resource with Lambda proxy integration, enable CORS, and deploy to stage `prod`.
5. **S3:** create a bucket, enable static website hosting and apply the [bucket policy](iam/s3-bucket-policy.json).
6. **Frontend:** edit the three placeholders in [`front-end/index.html`](front-end/index.html), upload it to the bucket, and open the website endpoint.
Screenshots for each step are in [`images/`](images/).


## Configuration
Replace these placeholders in `front-end/index.html`:
| Placeholder | Where to find it |
|---|---|
| `YOUR_USER_POOL_ID` | Cognito → User pool overview |
| `YOUR_CLIENT_ID` | Cognito → App clients |
| `YOUR_API_GATEWAY_URL` | API Gateway → Stages → `prod` → Invoke URL |


## Demo
![Login](images/app-login.png)
![Tasks](images/app-tasks.png)
## Future Improvements
- Delete button in the UI (the Lambda already supports `DELETE`)
- Per-user tasks using the Cognito user ID
- HTTPS hosting with CloudFront
- Infrastructure as code (AWS SAM or CloudFormation)
