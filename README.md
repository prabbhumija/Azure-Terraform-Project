# Azure Infrastructure Automation using Terraform

![Azure](https://img.shields.io/badge/Cloud-Microsoft%20Azure-blue)
![Terraform](https://img.shields.io/badge/IaC-Terraform-purple)
![Status](https://img.shields.io/badge/Status-Learning%20Project-orange)

## Overview

This project demonstrates Infrastructure as Code (IaC) using **Terraform and Microsoft Azure** to automate cloud infrastructure provisioning and organize resources using a modular, environment-based structure.

The project explores Terraform configuration, Azure provider integration, reusable modules, environment separation, and Azure Active Directory (Microsoft Entra ID) Service Principal integration.

The objective is to make infrastructure deployment more consistent, repeatable, manageable, and easier to maintain.

## Architecture

![Azure Terraform Architecture](architecture.png)

## Technology Stack

| Technology | Purpose |
|---|---|
| Microsoft Azure | Cloud infrastructure platform |
| Terraform | Infrastructure as Code |
| AzureRM Provider | Manage Azure resources |
| AzureAD Provider | Manage Microsoft Entra ID resources |
| HCL | Terraform configuration language |
| Git & GitHub | Version control and source code management |

## Project Structure

```text
Azure-Terraform-Project/
│
├── dev/                  # Development environment
├── staging/              # Staging environment
├── modules/              # Reusable Terraform modules
├── pipeline/             # Pipeline-related configurations
├── scripts/              # Supporting scripts
│
├── provider.tf           # Terraform and provider configuration
├── output.tf             # Terraform output definitions
├── architecture.png      # Infrastructure architecture diagram
└── README.md
```

## Key Concepts Implemented

- **Infrastructure as Code:** Provisioning and managing Azure infrastructure through Terraform configuration files.
- **Provider Configuration:** Integrating AzureRM and AzureAD providers.
- **Modular Architecture:** Organizing reusable infrastructure components into Terraform modules.
- **Environment Separation:** Maintaining separate development and staging configurations.
- **Service Principal Integration:** Working with Azure identity and application credentials.
- **Terraform Outputs:** Exposing useful deployment information through output variables.
- **Version Control:** Managing infrastructure code using Git and GitHub.

## Prerequisites

Make sure the following tools are installed:

- Microsoft Azure subscription
- Azure CLI
- Terraform (version 1.9 or later)
- Git
- Visual Studio Code (recommended)

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/prabbhumija/Azure-Terraform-Project.git

cd Azure-Terraform-Project
```

### 2. Authenticate with Azure

```bash
az login
```

Verify your active subscription:

```bash
az account show
```

If you have multiple subscriptions, select the correct one:

```bash
az account set --subscription "<SUBSCRIPTION_ID>"
```

### 3. Navigate to the environment

Choose the environment you want to work with:

```bash
cd dev
```

Make sure you are in the correct Terraform working directory containing the required `.tf` files and module references.

### 4. Initialize Terraform

```bash
terraform init
```

This downloads the required providers and initializes the working directory.

### 5. Validate the configuration

```bash
terraform validate
```

### 6. Review the execution plan

```bash
terraform plan
```

Review the proposed infrastructure changes before applying them.

### 7. Deploy infrastructure

```bash
terraform apply
```

Review the plan and confirm the deployment when prompted.

### 8. View Terraform outputs

```bash
terraform output
```

## Terraform Commands Reference

| Command | Description |
|---|---|
| `terraform init` | Initialize working directory |
| `terraform fmt -recursive` | Format Terraform files |
| `terraform validate` | Validate configuration |
| `terraform plan` | Preview infrastructure changes |
| `terraform apply` | Apply infrastructure changes |
| `terraform output` | Display output values |
| `terraform destroy` | Destroy managed infrastructure |

## Security Considerations

- Never commit Azure client secrets, passwords, access keys, or private keys.
- Keep sensitive `.tfvars` files out of Git.
- Do not commit Terraform state files.
- Use secure authentication practices when working with Service Principals.
- Remember that marking an output as `sensitive` hides it from normal CLI display but does not remove the secret from Terraform state.
- Review Terraform plans before applying or destroying infrastructure.

## Learning Resources & Credits

This project was developed as a hands-on learning exercise following the Terraform Azure course and Day 26 project by **Piyush Sachdeva**.

Original learning repository:

[Terraform Full Course – Azure](https://github.com/piyushsachdeva/Terraform-Full-Course-Azure/tree/main/lessons/day26)

Credit goes to the original creator for the learning material and project guidance. This repository is my learning implementation, with the configuration and deployment concepts explored and practiced hands-on.

## Author

**Prabhu Mija**

GitHub: [@prabbhumija](https://github.com/prabbhumija)

---

⭐ If you find this project useful, feel free to explore the repository and share feedback.
