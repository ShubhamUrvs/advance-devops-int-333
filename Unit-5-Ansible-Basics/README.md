# Unit 5 — Introduction to Ansible

Agentless configuration management with Ansible, covering SSH-based execution, control/managed node architecture, static & dynamic inventory files, ad-hoc commands, and Vagrant multi-VM lab setups.

---

## Directory Structure & Files

### Learnings
- [01-Ansible-Introduction-and-Architecture.md](./Learnings/01-Ansible-Introduction-and-Architecture.md) — Why Ansible, agentless architecture, Red Hat ecosystem, and transitioning from shell scripts to Ansible.
- [02-Inventory-and-SSH.md](./Learnings/02-Inventory-and-SSH.md) — INI/YAML inventories, host groups, SSH key authentication, and Ansible with Vagrant.

### Installation & Commands
- [Ansible-Installation.md](./Installation/Ansible-Installation.md) — Installing Ansible via `apt`, `dnf`, `pipx`/`pip`, and WSL2/macOS.
- [Ansible-Basic-Commands.md](./Commands/Ansible-Basic-Commands.md) — Essential `ansible` ad-hoc commands, modules (`ping`, `shell`, `copy`, `apt`, `service`), and `ansible-inventory`.

### Practicals
- [11-Install-Ansible-and-Inventory.md](./Practicals/11-Install-Ansible-and-Inventory.md) — **Practical 11:** Install Ansible, configure SSH keys, and create inventory files.
- [12-Ansible-Ad-Hoc-Commands.md](./Practicals/12-Ansible-Ad-Hoc-Commands.md) — **Practical 12 (Part A):** Run ad-hoc commands across managed hosts.

### Example Lab Files (`examples/`)
- [ansible.cfg](./examples/ansible.cfg) — Starter Ansible configuration file.
- [inventory.ini](./examples/inventory.ini) — Sample multi-group host inventory.
- [Vagrantfile](./examples/Vagrantfile) — Multi-VM Vagrant environment for testing Ansible locally.
