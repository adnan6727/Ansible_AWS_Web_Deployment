# AWS Ansible Web Deployment

Automated Nginx deployment on Ubuntu AWS EC2 instances using Ansible roles and Jinja2 templates.

## Features
- Reusable Nginx role
- Development and production inventory groups
- Dynamic HTML dashboard
- Nginx configuration validation and conditional reload
- HTTP health check

## Project structure
```text
deploy.yml
ansible.cfg
inventory.example
group_vars/
roles/nginx/
```

## Setup
1. Install Ansible on your controller.
2. Copy `inventory.example` to `inventory` and replace placeholder IPs and key paths.
3. Ensure SSH connectivity to both workers.
4. Run:
```bash
ansible all -m ping
ansible-playbook deploy.yml --syntax-check
ansible-playbook deploy.yml
ansible-playbook deploy.yml --limit dev
ansible-playbook deploy.yml --limit prod
```

## CI/CD roadmap
GitHub Actions workflow for syntax checks and deployment is planned, not included as a working pipeline. Configure secure runner access and credentials before adding deployment automation.
