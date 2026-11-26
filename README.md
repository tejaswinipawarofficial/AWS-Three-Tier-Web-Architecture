# AWS Three-Tier Web Architecture

## Project Overview
Successfully deployed and tested a three-tier web
application on Amazon Web Services (AWS).

## AWS Services Used
- Amazon EC2
- Amazon VPC
- Amazon S3
- Amazon Aurora MySQL
- Application Load Balancers
- AWS IAM
- AWS Systems Manager
- NAT Gateway
- Internet Gateway
- AWS Budgets

## Architecture
Browser -> Public Load Balancer -> Web Tier
-> Internal Load Balancer -> Application Tier
-> Aurora MySQL Database

## Technologies
- React.js
- Node.js
- Nginx
- MySQL
- Amazon Linux 2023

## Project Achievements
- Created a custom VPC with six subnets.
- Configured public and private networking.
- Configured IAM roles and security groups.
- Deployed frontend and backend on EC2.
- Configured two Application Load Balancers.
- Connected the backend to Aurora MySQL.
- Successfully tested database read and write operations.

## Deployment Changes
The deployed backend used mysql2, TLS database
connections and environment variables.
The frontend was built and served using Nginx.

## Limitations
This is an educational deployment.
Auto Scaling, permanent backend startup,
HTTPS and full API security are not implemented.
The repository contains sample code and deployment
documentation, not an exact copy of the running servers.

## Original Source
Based on the official AWS Three-Tier Web
Architecture Workshop.

https://github.com/aws-samples/aws-three-tier-web-architecture-workshop

Original AWS sample license and attribution retained.
