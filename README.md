# Serverless 3-Tier Architecture — User Management App

A cloud-native, serverless web application built on AWS that demonstrates a classic 3-tier architecture using fully managed services.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────┐
│                  PRESENTATION TIER                  │
│              Static HTML/CSS/JavaScript             │
│                  (S3 / Browser)                     │
└─────────────────────┬───────────────────────────────┘
                      │ HTTP Requests
┌─────────────────────▼───────────────────────────────┐
│                   LOGIC TIER                        │
│              AWS API Gateway + Lambda               │
│         (REST API — GET /users, POST /users)        │
└─────────────────────┬───────────────────────────────┘
                      │ Read / Write
┌─────────────────────▼───────────────────────────────┐
│                    DATA TIER                        │
│                  Amazon DynamoDB                    │
│               (NoSQL — Users Table)                 │
└─────────────────────────────────────────────────────┘
```

---

## AWS Services Used

| Service | Role |
|---|---|
| **Amazon S3** | Hosts the static frontend (index.html) |
| **Amazon API Gateway** | Exposes REST API endpoints |
| **AWS Lambda** | Handles business logic (add/retrieve users) |
| **Amazon DynamoDB** | Stores user data (NoSQL) |
| **AWS IAM** | Manages permissions between services |

---

## Features

- Add a new user (name + email)
- Retrieve and display all users
- Fully serverless — no servers to manage or provision
- Scales automatically with demand

---

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/users` | Retrieve all users |
| `POST` | `/users` | Add a new user |

### POST /users — Request Body
```json
{
  "name": "John Doe",
  "email": "john@example.com"
}
```

---

## Project Structure

```
3-Tier-Architecture-Serverless/
│
├── index.html        # Frontend UI (Presentation Tier)
└── README.md         # Project documentation
```

---

## How It Works

1. The user opens `index.html` in a browser
2. Clicking **Load Users** sends a `GET` request to API Gateway → Lambda → DynamoDB
3. Filling out the form and clicking **Add User** sends a `POST` request through the same chain
4. Lambda reads/writes to DynamoDB and returns the response to the frontend

---

## Setup & Deployment

### Prerequisites
- AWS Account
- AWS CLI configured
- IAM permissions for Lambda, API Gateway, DynamoDB

### Steps

1. **DynamoDB** — Create a table named `Users` with `email` as the partition key
2. **Lambda** — Deploy functions for `getUsers` and `addUser` with DynamoDB access
3. **API Gateway** — Create a REST API, wire `GET /users` and `POST /users` to your Lambda functions, enable CORS
4. **Frontend** — Update `API_URL` in `index.html` with your API Gateway invoke URL, then open in a browser or host on S3

---

## Author

**Keenan Kelly**  
Cloud Projects Portfolio — [github.com/keenannkelly](https://github.com/keenannkelly)
