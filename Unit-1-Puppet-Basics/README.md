# Unit 1 — Puppet Basics

Introduction to Configuration Management, pull vs. push architectures, Puppet Master/Agent concepts, Certificate Authority (CA), Facter facts, and writing local Puppet manifests.

---

## Directory Structure & Files

### Learnings
- [01-Configuration-Management.md](./Learnings/01-Configuration-Management.md) — Configuration drift, pull vs. push models, declarative vs. imperative approaches, and idempotency.
- [02-Puppet-Introduction-and-Architecture.md](./Learnings/02-Puppet-Introduction-and-Architecture.md) — Puppet purpose, Master/Agent workflow, catalog compilation, and isolated development.
- [03-Manifests-Resources-and-Facter.md](./Learnings/03-Manifests-Resources-and-Facter.md) — Resource abstraction, manifests (`.pp`), templates, CA certificates, and Facter facts.

### Installation & Commands
- [Puppet-Installation-Overview.md](./Installation/Puppet-Installation-Overview.md) — Installing Puppet Bolt/Agent and setting up the local learning environment.
- [Puppet-Commands.md](./Commands/Puppet-Commands.md) — Essential `puppet apply`, `puppet resource`, `puppet parser`, and `facter` CLI commands.

### Practicals & Manifests
- [01-VirtualBox-and-Learning-VMs.md](./Practicals/01-VirtualBox-and-Learning-VMs.md) — **Practical 01:** Install VirtualBox and import learning VMs.
- [02-Local-Puppet-Manifest.md](./Practicals/02-Local-Puppet-Manifest.md) — **Practicals 02 & 03:** Install/configure Puppet and apply local manifests.
- [hello.pp](./manifests/hello.pp) — Sample Puppet manifest demonstrating file, package, and notify resources.
