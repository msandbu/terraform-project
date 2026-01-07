<!-- Use this file to provide workspace-specific custom instructions to Copilot. -->

# Terraform Project Guidelines

## Project Overview
This is a Terraform infrastructure-as-code project for managing AWS resources.

## Development Rules
- Run `terraform validate` to check configuration syntax
- Run `terraform fmt -recursive` to format files before committing
- Always use `terraform plan` before `terraform apply`
- Keep sensitive data in `.tfvars` files (not in version control)
- Use modules in the `modules/` directory for reusable components
- Maintain separate configurations for different environments in `environments/`

## File Structure
- `main.tf`: Primary Terraform configuration
- `variables.tf`: Input variable definitions
- `outputs.tf`: Output definitions
- `terraform.tfvars`: Variable values
- `modules/`: Reusable Terraform modules
- `environments/`: Environment-specific configurations
