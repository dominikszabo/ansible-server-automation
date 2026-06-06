# ansible-server-automation

Ansible server configuration for AWS EC2 instances provisioned by `terraform-aws-webapp`.

## Structure

```
├── inventories/            # Static (staging) + dynamic (production via aws_ec2)
├── roles/                  # common, nginx, postgresql, app_deploy, hardening
├── playbooks/              # site.yml, audit.yml
├── molecule/               # Docker-based testing
├── requirements.yml        # Collections + roles
└── .github/workflows/      # ci.yml, deploy.yml
```

## Usage

```bash
# Static inventory
ansible-playbook -i inventories/staging/hosts.ini playbooks/site.yml

# Dynamic inventory (AWS)
ansible-playbook playbooks/site.yml
```

## CI/CD

- PR: `ansible-lint` + `molecule test`
- Push to main: Release tag; `deploy.yml` on `repository_dispatch`
- External trigger from terraform-aws-webapp

## Terraform Integration

Three methods:
1. **aws_ec2 plugin** — filters by `ProvisionedBy=terraform-aws-webapp` tag
2. **aws_ssm plugin** — discovers instances by tag
3. **S3 state reader** — reads `terraform.tfstate` from S3

### Documented Workflow

1. `terraform-aws-webapp` provisions EC2 + RDS
2. Terraform outputs written to S3: `s3://szabo-terraform-state/terraform-aws-webapp/outputs.json`
3. `ansible-server-automation` discovers EC2 instances via `aws_ec2` plugin using tag `ProvisionedBy=terraform-aws-webapp`
4. Playbooks apply configuration (Nginx, PostgreSQL, app deploy, hardening)
