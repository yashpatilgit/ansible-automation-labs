# Ansible Labs

This repository contains my Ansible setup for practice, AWS automation, and DevOps learning.  
It includes playbooks, roles, inventory structure, and AWS automation using boto3, AWS collections, and Ansible Vault.

---

# 📁 Project Structure

ansible-labs/

├── inventory/
│   → Inventory files (no real IPs included, only structure for practice)

├── playbooks/
│   ├── practice playbooks/
│   └── aws playbooks/
│
│   → Contains all automation playbooks

├── roles/
│   → Roles created using ansible-galaxy init (example: httpd role)

├── group_vars/
│   → Stores variables (including encrypted vault files)

├── ansible.cfg
│   → Configuration file for Ansible behavior

├── README.md
└── vault-password
    → Vault password file (DO NOT push to GitHub)

---

# ⚙️ Required Installations

## Install boto3 (AWS Python SDK)

```bash
pip install boto3

## Pre requisites
ansible-galaxy collection install amazon.aws.ec2_instance