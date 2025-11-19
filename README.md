# Ansible Deployment for Momento (Node.js Frontend + Java Backend)

This repository contains a **single-playbook Ansible deployment** designed for:

- **Frontend**: React application served via PM2
- **Backend**: Java executable JAR managed by systemd
- **Nginx**: Templated reverse proxy using Jinja2
- **SSL**: Automated with Certbot
- **Logging**: AWS CloudWatch Unified Agent with strict log group naming `/ec2/{env}/{project}/{component}`

---

## Repository Structure

- `site.yml` – Master playbook handling both **staging** and **production** environments
- `inventories/hosts.ini` – Server inventory
- `inventories/group_vars/staging/` and `prod/` – Environment-specific variables
- `inventories/group_vars/all/vault.yml` – Vault-encrypted deployment key
- Roles: `common`, `frontend`, `backend`, `nginx`, `certbot`, `cloudwatch`
- `templates/` – Jinja2 templates for Nginx, systemd, PM2, CloudWatch
- `secrets/` – Environment `.env` files (`staging.env`, `prod.env`) **DO NOT COMMIT unencrypted secrets**

---

## Prerequisites

- **Ansible** installed on your controller machine
- **AWS CLI** configured with permissions for CloudWatch
- EC2 instances with the proper IAM role for CloudWatch (`CloudWatchAgentServerPolicy`)
- SSH access to servers using a private key (stored encrypted via Ansible Vault)

---

## Quick Start

1. **Configure Inventory**
   Edit `inventories/hosts.ini` with your target servers and correct `ansible_user`:

   ```ini
   [staging]
   staging-server ansible_host=<STAGING_IP> ansible_user=ubuntu

   [production]
   prod-server ansible_host=<PROD_IP> ansible_user=ubuntu


2. Add Vault Key
Place your SSH private deployment key in inventories/group_vars/all/vault.yml:

deploy_private_key: |
  -----BEGIN OPENSSH PRIVATE KEY-----
  ...
  -----END OPENSSH PRIVATE KEY-----


Encrypt the file:

ansible-vault encrypt inventories/group_vars/all/vault.yml


Add Environment Secrets
Place .env files in secrets/:

secrets/staging.env
secrets/prod.env


Note: Ensure secrets/ is in .gitignore.

Run the Playbook
Execute for staging:
ansible-playbook -i inventories/hosts.ini site.yml --limit staging --ask-vault-pass


Execute for production:
ansible-playbook -i inventories/hosts.ini site.yml --limit production --ask-vault-pass


Verify Deployment
Open your application in a browser (HTTPS should work)

Check AWS CloudWatch logs:
/ec2/staging/momento/nginx
/ec2/staging/momento/frontend
/ec2/staging/momento/backend
/ec2/prod/momento/nginx
/ec2/prod/momento/frontend
/ec2/prod/momento/backend

Security Notes
Never commit unencrypted private keys or secrets.
Ensure EC2 instances have the necessary IAM role for CloudWatch access.
DNS must point to your server before running Certbot.

Task Compliance
This repository follows all Stage 5 requirements:
One unified playbook for both environments.
Encrypted deployment keys with Ansible Vault.
Secrets injection via .env files.
Process management via PM2 (frontend) and systemd (backend).
Dynamic Nginx templating and SSL automation.
Centralized logging in CloudWatch with strict naming conventions.