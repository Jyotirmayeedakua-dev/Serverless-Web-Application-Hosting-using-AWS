# Serverless-Web-Application-Hosting-using-AWS
# AWS Static Website Hosting with CloudFront and Serverless Backend Integration

## 📌 Project Overview

This project demonstrates how to host a static frontend application using Amazon S3 and Amazon CloudFront while integrating backend functionality through Amazon API Gateway and AWS Lambda.

The objective was to build and test a simple cloud-based application where users can access a frontend through CloudFront and receive a backend response from a Lambda function through API Gateway.

## 🎯 Project Objectives

- Host a static website using Amazon S3.
- Deliver frontend content through Amazon CloudFront.
- Integrate a serverless backend using Amazon API Gateway.
- Configure AWS Lambda to process backend requests.
- Establish communication between frontend JavaScript and backend API.
- Test frontend and backend integration through a browser.

## 🛠️ AWS Services and Technologies

| Service | Purpose |
|---|---|
| Amazon S3 | Static website file storage |
| Amazon CloudFront | Content delivery and frontend access |
| Amazon API Gateway | Backend API endpoint |
| AWS Lambda | Serverless backend processing |
| AWS IAM | Permissions and access management |
| HTML, CSS, JavaScript | Frontend development |

## 🏗️ Architecture and Workflow

1. Created an Amazon S3 bucket and uploaded the `index.html` frontend file.
2. Configured Amazon CloudFront to serve the frontend application.
3. Set `index.html` as the default root object.
4. Created an API Gateway API and configured its integration with AWS Lambda.
5. Created a Lambda function to return a successful backend response.
6. Configured CORS to allow frontend-to-backend communication.
7. Connected the frontend JavaScript to the backend API endpoint.
8. Tested the complete application through the CloudFront distribution URL.

## ⚙️ Implementation Details

### 1. Amazon S3 Configuration
- Created an S3 bucket.
- Uploaded the frontend `index.html` file.
- Used S3 to store the static website content.

### 2. Amazon CloudFront Configuration
- Created a CloudFront distribution.
- Configured the S3 origin.
- Set the default root object to `index.html`.
- Accessed the frontend through the CloudFront distribution URL.

### 3. Amazon API Gateway Configuration
- Created an API Gateway API.
- Configured the backend API integration.
- Configured the deployment stage.
- Verified the API endpoint response.

### 4. AWS Lambda Configuration
- Created a Lambda function for backend processing.
- Integrated the function with API Gateway.
- Returned a successful response to frontend requests.

### 5. CORS Configuration
Configured CORS to allow the frontend application to communicate with the backend API.

- Allowed Origin: Frontend S3 website origin
- Allowed Methods: GET and OPTIONS
- Allowed Headers: Content-Type

## 🧪 Testing and Results

Successfully verified the following:

- Frontend application accessible through the CloudFront URL.
- HTML frontend loaded successfully.
- API Gateway returned a successful backend response.
- Lambda integration worked through API Gateway.
- Frontend successfully displayed the backend response without requiring a page reload.

### Successful Backend Response

"Success! Your frontend is connected to AWS Lambda through API Gateway and CloudFront."

**Result:** Successfully demonstrated frontend and serverless backend integration using AWS services.

## 📚 Key Learnings

- Static website hosting with Amazon S3.
- Content delivery using Amazon CloudFront.
- Serverless backend architecture.
- API Gateway and Lambda integration.
- CORS configuration.
- Frontend and backend communication.
- AWS console configuration and troubleshooting.

## 🚀 Future Improvements

- Automate deployment using GitHub Actions.
- Implement infrastructure provisioning using Terraform.
- Improve API security and access control.
- Configure CloudWatch monitoring and logging.
- Implement automated application testing.

## 👩‍💻 Author

Cloud & DevOps Engineering Practice Project

**Technologies:** AWS | S3 | CloudFront | API Gateway | Lambda | IAM | HTML | CSS | JavaScript
