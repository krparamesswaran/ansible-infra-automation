# Ansible Infrastructure Automation

Automated Linux environment provisioning and containerized web app deployment using Ansible and Docker.

## What it does
- Installs and configures Docker on a Linux host using Ansible
- Deploys a Jinja2-templated web application into an Nginx container
- Exposes the app on port 8080 with persistent volume mounting
- Fully idempotent — safe to run multiple times

## Stack
- Ansible 2.16
- Docker 29.1
- Nginx
- Jinja2 templates
- YAML
- Linux/WSL (RHEL-compatible)

## How to run
```bash
ansible-playbook -i inventory/hosts playbook.yml
```

## Project structure
```
ansible-infra-automation/
├── inventory/hosts          # Target hosts
├── playbook.yml             # Main playbook
└── roles/
    ├── docker/              # Docker installation and service config
    └── webserver/           # Nginx container deployment and templating
```
