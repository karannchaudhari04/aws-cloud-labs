# ☁️ AWS Cloud Labs

A hands-on learning repository documenting my journey of learning **Amazon Web Services (AWS)** through practical implementations, cloud infrastructure experiments, and Infrastructure as Code (IaC).

This repository contains practical AWS exercises using the AWS Management Console, AWS CLI, and **AWS CloudFormation with YAML templates**.

My goal is to develop practical cloud computing and infrastructure automation skills while building a portfolio of real-world AWS implementations.

## 🎯 Objectives

- Gain hands-on experience with AWS services.
- Understand cloud infrastructure and resource management.
- Learn Infrastructure as Code (IaC) using AWS CloudFormation.
- Automate AWS resource provisioning using YAML templates.
- Practice deploying, configuring, and managing cloud resources.
- Document practical implementations and troubleshooting experiences.

## 🛠️ Technologies & Tools

| Technology | Purpose |
|---|---|
| Amazon Web Services (AWS) | Cloud platform |
| AWS CloudFormation | Infrastructure as Code |
| YAML | Infrastructure configuration |
| AWS Management Console | Resource management |
| AWS CLI | Command-line interaction |
| Git & GitHub | Version control and documentation |

## 📂 Repository Structure

```text
aws-cloud-labs/
│
├── README.md
│
├── s3-bucket.yaml
│
└── (More AWS labs coming soon...)
```

The repository will be expanded as I complete additional practical implementations.

## 🧪 Practical Labs

### 1. Amazon S3 – Create an S3 Bucket

**File:** `s3-bucket.yaml`

**AWS Service:** Amazon Simple Storage Service (S3)

**Tool:** AWS CloudFormation

**Description:**

Created an Amazon S3 bucket using an AWS CloudFormation template written in YAML. This practical demonstrates how to provision cloud storage resources using Infrastructure as Code instead of manually creating them through the AWS Management Console.

**Key Concepts:**
- AWS CloudFormation template structure.
- `Resources` section.
- `AWS::S3::Bucket` resource type.
- S3 bucket creation and configuration.
- CloudFormation stack deployment.

**Deployment:**

```bash
aws cloudformation create-stack \
  --stack-name s3-bucket-stack \
  --template-body file://s3-bucket.yaml
```

**Verify Deployment:**

```bash
aws cloudformation describe-stacks \
  --stack-name s3-bucket-stack
```

**Cleanup:**

Delete the S3 bucket after emptying it, then delete the CloudFormation stack:

```bash
aws cloudformation delete-stack \
  --stack-name s3-bucket-stack
```

> Note: The bucket name must be globally unique. Update the bucket name in the template if it is already taken.

---

## 🚀 Upcoming Labs

The following practicals are planned as I progress through AWS:

| No. | Practical | AWS Service | Status |
|---|---|---|---|
| 01 | Create an S3 Bucket | S3, CloudFormation | Completed |
| 02 | Launch an EC2 Instance | EC2, CloudFormation | Planned |
| 03 | Create IAM Roles and Policies | IAM, CloudFormation | Planned |
| 04 | Create a VPC and Subnets | VPC, CloudFormation | Planned |
| 05 | Configure Security Groups | EC2, VPC | Planned |
| 06 | Configure Internet Gateway | VPC | Planned |
| 07 | Configure Application Load Balancer | ELB | Planned |
| 08 | Configure Auto Scaling | EC2, Auto Scaling | Planned |

*This roadmap will evolve as I explore more AWS services and DevOps practices.*

## 📚 Learning Approach

For each practical implementation, I follow this process:

1. Understand the AWS service and its purpose.
2. Explore the service through the AWS Management Console.
3. Implement the infrastructure using CloudFormation and YAML.
4. Deploy and verify the resources.
5. Troubleshoot errors and understand the underlying concepts.
6. Document the implementation and maintain the code on GitHub.
7. Clean up resources to avoid unnecessary AWS charges.

## 🔐 Security & Best Practices

- Never commit AWS Access Keys, Secret Access Keys, or credentials.
- Use IAM roles and follow the principle of least privilege.
- Avoid hardcoding sensitive information in templates.
- Validate CloudFormation templates before deployment.
- Monitor AWS resource usage and associated costs.
- Delete unused resources after completing practical exercises.

## 📈 Repository Progress

This is an ongoing hands-on learning repository. New practical implementations, CloudFormation templates, and AWS experiments will be added as I continue learning.

**Learning by doing. Building with AWS. Automating with IaC.**

---

⭐ If you find this repository useful, feel free to explore the practical implementations.

**GitHub:** [@karannchaudhari04](https://github.com/karannchaudhari04)
