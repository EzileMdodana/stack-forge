# AWS Infrastructure: Dual-Pattern Deployment

This repository contains two distinct Infrastructure as Code (IaC) patterns for deploying a secure, scalable web application on AWS using CloudFormation.

## Overview
* **Pattern 1 (NLB/Private):** A "Gateway-Only" architecture. The infrastructure is entirely private. All traffic must pass through the API Gateway, ensuring that authentication and request validation are handled before traffic reaches the backend.
* **Pattern 2 (ALB/Public):** A "Hybrid-Access" architecture. The Application Load Balancer is internet-facing, allowing for direct web access or routed access via the API Gateway.

## Architecture Patterns

### 1. `template-nlb.yaml` (The Private Fortress)
* **Use Case:** Highly sensitive applications where you want to ensure all incoming traffic is authenticated by the API Gateway before reaching your server.
* **Key Components:**
    * Internal Network Load Balancer (NLB) in private subnets.
    * No public IP addresses for the application layer.
    * API Gateway acts as the mandatory gatekeeper.

### 2. `template-alb.yaml` (The Flexible Front-End)
* **Use Case:** Standard web applications where you may want to support direct browser traffic alongside API calls.
* **Key Components:**
    * Internet-facing Application Load Balancer (ALB) in public subnets.
    * Supports Layer 7 features (path-based routing, header manipulation).
    * Multiple entry points: Public DNS or API Gateway.

## Getting Started

### Deployment Commands
To deploy these stacks using the AWS CLI:

1. **Deploy the Private NLB Pattern:**
   ```bash
   aws cloudformation create-stack \
     --stack-name my-private-app \
     --template-body file://template-nlb.yaml \
     --parameters ParameterKey=DBPassword,ParameterValue=YourSecretPassword123 \
     --capabilities CAPABILITY_IAM

2. **Deploy the Public ALB Pattern:**
    aws cloudformation create-stack \
  --stack-name my-public-app \
  --template-body file://template-alb.yaml \
  --parameters ParameterKey=DBPassword,ParameterValue=YourSecretPassword123 \
  --capabilities CAPABILITY_IAM    

**Security Considerations**
Access Control: The NLB pattern is inherently more secure for internal-only services. The ALB pattern requires additional security hardening (e.g., AWS WAF, Security Groups).

SSM Integration: Both templates include VPC Endpoints for Systems Manager (SSM), allowing you to manage your EC2 instances via "Session Manager" without needing SSH access.   

