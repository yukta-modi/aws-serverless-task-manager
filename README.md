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
