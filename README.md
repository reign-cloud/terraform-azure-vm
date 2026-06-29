# Terraform Azure VM Provisioning

Terraform configurations for provisioning virtual machines in Microsoft Azure using two different approaches.

## Project Overview

This project demonstrates infrastructure as code (IaC) using Terraform to deploy and manage Azure resources including virtual machines, virtual networks, public IP addresses, and SSH key authentication.

## Structure

- `azure-vm/` - Direct Terraform resource blocks for VM provisioning
- `azure-vm-modules/` - Reusable module-based approach for the same infrastructure

## Technologies Used

- Terraform
- Microsoft Azure
- Azure CLI
- WSL/Linux

## Prerequisites

- Terraform installed
- Azure CLI installed and authenticated
- Active Azure subscription

## Usage

Clone the repo and navigate into either approach:

```bash
cd azure-vm/
terraform init
terraform plan
terraform apply
```

Both `azure-vm/` and `azure-vm-modules/` follow the same init → plan → apply workflow. Run `terraform destroy` when done to avoid ongoing Azure costs.

## Key Learnings

- Direct resource blocks (`azure-vm/`) are faster to read top-to-bottom but get repetitive across multiple VMs
- The module-based approach (`azure-vm-modules/`) trades some upfront complexity for reusability — adding a second VM means passing new variables into the module rather than duplicating resource blocks
- SSH key authentication was configured at the resource level rather than relying on Azure-generated passwords, for better security practice and easier automation downstream