# Serverless 3-Tier Architecture — User Management App

A cloud-native, serverless web application built on AWS that demonstrates a classic 3-tier architecture using fully managed services.

---

# 🎥 Watch Me Build This Lab!
**[▶️ Watch Here](https://www.tella.tv/video/vid_cmlq3ghzr002n04lhg1ia8uf5/embed?b=0&title=1&a=1&loop=0&t=0&muted=0&wt=1&o=1)**


## Architecture Overview

<img width="945" height="761" alt="Screenshot 2026-05-10 at 8 53 37 PM" src="https://github.com/user-attachments/assets/60351f55-e5e3-46f6-b2e1-b049cc96b55c" />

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

## How It Works

1. The user opens `index.html` in a browser
2. Clicking **Load Users** sends a `GET` request to API Gateway → Lambda → DynamoDB
3. Filling out the form and clicking **Add User** sends a `POST` request through the same chain
4. Lambda reads/writes to DynamoDB and returns the response to the frontend

---

### Steps
## Step 1: Create the S3 Bucket

1. Navigate to **S3** in the AWS Console.
2. Click **Create Bucket**.
3. Enter a unique bucket name (e.g., `my-front-end-user-manage`).
4. **Public Access Settings**: Ensure "Block all public access" is enabled.
5. **Versioning**: Leave versioning disabled.
6. Click **Create Bucket**.

## Step 2: Upload Website Files

1. Open the newly created bucket.
2. Upload your website files (e.g., a basic HTML file) by dragging and dropping them into the bucket.
3. Confirm the upload is successful.

## Step 3: Enable Static Website Hosting

1. Go to the **Properties** tab of your S3 bucket.
2. Scroll down to the **Static website hosting** section and click **Enable**.
3. Provide the name of your HTML file (e.g., `index.html`) when prompted for the index document.
4. Save the changes.

## Step 4: Create a CloudFront Distribution

1. Navigate to **CloudFront** in the AWS Console.
2. Click **Create distribution**.
3. Select your S3 bucket as the origin.
4. Complete the creation process and wait for the distribution to deploy (this may take a few moments).

## Step 5: Configure S3 Bucket Permissions

To allow CloudFront to access the files in your private S3 bucket, you must update the bucket policy:

1. Copy the **Amazon Resource Name (ARN)** of your S3 bucket.
2. Go to the **Permissions** tab of your S3 bucket and click **Edit** on the Bucket Policy.
3. Ensure the policy includes the correct resource ARN.
4. **Crucial Step**: Add a forward slash and an asterisk (`/*`) to the end of the bucket ARN in the policy (e.g., `arn:aws:s3:::your-bucket-name/*`). This allows CloudFront to access all objects within the bucket.
5. Save the bucket policy.

## Step 6: Verify the Deployment

1. Once the CloudFront distribution is ready, copy the distribution's domain name/URL.
2. Open a web browser and navigate to that URL.
3. Confirm that the static website loads correctly.

---

## Author

**Keenan Kelly**  
Cloud Projects Portfolio — [github.com/keenannkelly](https://github.com/keenannkelly)
