# AWS VPC Infrastructure using Terraform (`vpc-terraform`)

This repository contains Terraform configuration files to provision a secure, scalable, and highly available **Virtual Private Cloud (VPC)** on Amazon Web Services (AWS). It follows infrastructure-as-code (IaC) best practices, decoupling networking components into dedicated configuration files for better readability and maintainability.

---

## 🏗️ Architecture Overview

The configuration sets up a standard AWS networking foundation designed to host multi-tier applications securely. 

* **VPC:** A isolated virtual network environment.
* **Subnets:** Public subnets (facing the internet) and Private subnets (isolated backend resources).
* **Internet Gateway (IGW):** Allows communication between resources in your public subnets and the internet.
* **Route Tables:** Controls and directs network traffic flow between subnets and the Internet Gateway.

---

## 📁 Repository Structure

The project is organized into the following explicit Terraform files:

| File Name | Description |
| :--- | :--- |
| `provider.tf` | Defines the AWS provider and configures the required Terraform version. |
| `vpc.tf` | Configures the main AWS VPC resource, including CIDR blocks and DNS settings. |
| `subnets.tf` | Provisions public and private subnets across multiple Availability Zones (AZs). |
| `igw.tf` | Attaches an Internet Gateway to the VPC to enable public internet routing. |
| `routetable.tf` | Defines route tables and creates explicit route table associations for the subnets. |
| `.terraform.lock.hcl` | Automatically generated file that locks provider versions for consistency. |
| `.gitignore` | Prevents local state files (`.tfstate`), backup files, and sensitive `.tfvars` from being pushed to version control. |

---

## 🚀 Getting Started

### Prerequisites
* [Terraform](https://developer.hashicorp.com/terraform/downloads) installed locally (v1.0+ recommended).
* An Active [AWS Account](https://aws.amazon.com/).
* [AWS CLI](https://aws.amazon.com/cli/) configured with appropriate IAM permissions (AdministratorAccess or specific EC2/VPC permissions).

### Deployment Steps

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/AnirudhR1204/vpc-terraform.git](https://github.com/AnirudhR1204/vpc-terraform.git)
   cd vpc-terraform
