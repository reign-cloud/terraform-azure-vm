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