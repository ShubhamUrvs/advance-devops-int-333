# Unit 6 — Advanced Ansible

Building modular, reusable automation with Ansible Playbooks, Roles, Handlers, Variables, Facts, Prompts, Tags, Blocks, AWS EC2 deployments, and end-to-end Terraform + Ansible workflows.

---

## Directory Structure & Files

### Learnings
- [01-Playbooks-and-Roles.md](./Learnings/01-Playbooks-and-Roles.md) — YAML playbook anatomy, task execution, and standardized Ansible role directory layout.
- [02-Variables-Facts-Handlers-and-Tags.md](./Learnings/02-Variables-Facts-Handlers-and-Tags.md) — Variable precedence, Ansible facts, `vars_prompt`, handlers (`notify`), tags, and error-handling blocks.
- [03-Ansible-AWS-Deployment.md](./Learnings/03-Ansible-AWS-Deployment.md) — Deploying and configuring applications on AWS EC2 instances with Ansible.

### Installation & Commands
- [Ansible-Advanced-Setup.md](./Installation/Ansible-Advanced-Setup.md) — Setting up `ansible-lint`, collections, AWS dependencies (`boto3`), and vault/SSH config.
- [Advanced-Ansible-Commands.md](./Commands/Advanced-Ansible-Commands.md) — Reference for `ansible-playbook`, `--check`, `--diff`, `--tags`, `ansible-galaxy`, and `ansible-vault`.

### Practicals
- [12-Playbook-Package-and-Service.md](./Practicals/12-Playbook-Package-and-Service.md) — **Practical 12 (Part B):** Write and execute playbooks for package and service management.
- [13-AWS-Application-Deployment.md](./Practicals/13-AWS-Application-Deployment.md) — **Practical 13:** Deploy a sample web application on AWS EC2 using Ansible.
- [15-End-to-End-Terraform-Ansible.md](./Practicals/15-End-to-End-Terraform-Ansible.md) — **Practical 15:** Provision infrastructure with Terraform and configure it automatically with Ansible.

### Automation Projects (`project/`)
- **Webserver Role & Playbook (`project/webserver-playbook/`):**
  - [ansible.cfg](./project/webserver-playbook/ansible.cfg), [inventory.ini](./project/webserver-playbook/inventory.ini), [site.yml](./project/webserver-playbook/site.yml)
  - **Role `webserver`:** [defaults/main.yml](./project/webserver-playbook/roles/webserver/defaults/main.yml), [tasks/main.yml](./project/webserver-playbook/roles/webserver/tasks/main.yml), [handlers/main.yml](./project/webserver-playbook/roles/webserver/handlers/main.yml), [templates/index.html.j2](./project/webserver-playbook/roles/webserver/templates/index.html.j2)
- **AWS EC2 Deploy (`project/aws-deploy/`):**
  - [deploy-ec2-app.yml](./project/aws-deploy/deploy-ec2-app.yml), [inventory.aws.ini.example](./project/aws-deploy/inventory.aws.ini.example)
- **Terraform + Ansible Pipeline (`project/terraform-ansible/`):**
  - [main.tf](./project/terraform-ansible/main.tf), [variables.tf](./project/terraform-ansible/variables.tf), [outputs.tf](./project/terraform-ansible/outputs.tf), [inventory.tpl](./project/terraform-ansible/inventory.tpl), [configure.yml](./project/terraform-ansible/configure.yml)
