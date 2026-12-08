# Unit 4 — Infrastructure as Code with Terraform

Infrastructure as Code (IaC) using Terraform, covering HCL syntax, core workflow (`init`, `plan`, `apply`, `destroy`), cloud providers (AWS/Azure/GCP), state management, reusable modules, workspaces, security best practices, and Terraform + Ansible integration.

---

## Directory Structure & Files

### Learnings
- [01-Terraform-and-IaC.md](./Learnings/01-Terraform-and-IaC.md) — IaC fundamentals, Terraform benefits, architecture, and lifecycle workflow.
- [02-Configuration-Resources-and-State.md](./Learnings/02-Configuration-Resources-and-State.md) — HCL configuration files, resource dependencies, state management, modules, and workspaces.
- [03-Cloud-Providers-and-Security.md](./Learnings/03-Cloud-Providers-and-Security.md) — Multi-cloud providers (AWS, Azure, GCP), Terraform + Ansible workflows, and security practices.

### Installation & Commands
- [Terraform-Installation.md](./Installation/Terraform-Installation.md) — Installing Terraform CLI across Linux, macOS, and Windows.
- [Terraform-Commands.md](./Commands/Terraform-Commands.md) — Reference for `terraform init`, `validate`, `plan`, `apply`, `state`, `workspace`, and `destroy`.

### Practicals
- [14-Terraform-Local-Resource.md](./Practicals/14-Terraform-Local-Resource.md) — **Practical 14:** Install Terraform and provision local resources without cloud costs.
- [15-Terraform-Ansible-Workflow.md](./Practicals/15-Terraform-Ansible-Workflow.md) — **Practical 15:** Overview of Terraform provisioning paired with Ansible configuration.

### Terraform Templates & Modules
- **Local Demo (`terraform/local-demo/`):**
  - [main.tf](./terraform/local-demo/main.tf), [variables.tf](./terraform/local-demo/variables.tf), [outputs.tf](./terraform/local-demo/outputs.tf)
- **AWS EC2 Demo (`terraform/aws-ec2-demo/`):**
  - [main.tf](./terraform/aws-ec2-demo/main.tf), [variables.tf](./terraform/aws-ec2-demo/variables.tf), [outputs.tf](./terraform/aws-ec2-demo/outputs.tf)
  - **Reusable Module (`modules/ec2_webserver/`):** [main.tf](./terraform/aws-ec2-demo/modules/ec2_webserver/main.tf), [variables.tf](./terraform/aws-ec2-demo/modules/ec2_webserver/variables.tf), [outputs.tf](./terraform/aws-ec2-demo/modules/ec2_webserver/outputs.tf)
