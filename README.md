# Terraform Project

A Terraform infrastructure-as-code project for managing AWS resources.

## Prerequisites

- Terraform >= 1.0
- AWS CLI configured with appropriate credentials
- AWS Account

## Project Structure

```
.
├── main.tf              # Main Terraform configuration
├── variables.tf         # Variable definitions
├── outputs.tf           # Output definitions
├── terraform.tfvars     # Variable values
├── modules/             # Reusable Terraform modules
└── environments/        # Environment-specific configurations
```

## Getting Started

1. **Initialize Terraform**
   ```bash
   terraform init
   ```

2. **Format and validate the configuration**
   ```bash
   terraform fmt -recursive
   terraform validate
   ```

3. **Plan the deployment**
   ```bash
   terraform plan -out=tfplan
   ```

4. **Apply the configuration**
   ```bash
   terraform apply tfplan
   ```

## Variables

Update `terraform.tfvars` with your desired values:
- `aws_region`: AWS region (default: us-east-1)
- `environment`: Environment name (default: dev)
- `project_name`: Project name (default: my-project)

## Outputs

Defined outputs will be displayed after applying the configuration.

## Destroying Resources

To destroy all resources created by this configuration:
```bash
terraform destroy
```

## Best Practices

- Always run `terraform plan` before `terraform apply`
- Keep sensitive data out of version control
- Use modules for reusable components
- Maintain separate state files for different environments
- Review and test changes before applying to production

## License

MIT
