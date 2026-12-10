# terraform-github

Terraform configuration that manages the public repository `devops-terraform-lab`:
the repository itself, protection of `main` and a webhook.

```bash
cp terraform.tfvars.example terraform.tfvars   # replace the placeholders
read -r -s -p 'GitHub token: ' GITHUB_TOKEN; printf '\n'; export GITHUB_TOKEN
terraform init
terraform plan -out=lab.tfplan                 # review the plan
terraform apply lab.tfplan
```

The classic token needs `public_repo` and `read:org` (branch protection uses the GraphQL API).

The repository name must be free for a new infrastructure. For an existing one you need the
original state or `terraform import`: cloning this repository does not restore Terraform state.
