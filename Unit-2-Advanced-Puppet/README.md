# Unit 2 — Advanced Puppet

Deep dive into Puppet resource ordering, custom modules, classes, custom functions, Embedded Puppet (EPP) templates, Master-Agent communication, and scaling Puppet environments.

---

## Directory Structure & Files

### Learnings
- [01-Puppet-Configuration-and-Resources.md](./Learnings/01-Puppet-Configuration-and-Resources.md) — Package/Service/File relationships, metaparameters (`require`, `notify`, `subscribe`), and configuration files.
- [02-Modules-Classes-and-Functions.md](./Learnings/02-Modules-Classes-and-Functions.md) — Module layout, parameterized classes, custom functions, and dynamic configuration.
- [03-Web-Servers-Clusters-and-Scaling.md](./Learnings/03-Web-Servers-Clusters-and-Scaling.md) — Monitoring web servers, load-balancing clusters, and scaling Puppet server deployments.

### Installation & Commands
- [Puppet-Server-Agent-Setup.md](./Installation/Puppet-Server-Agent-Setup.md) — Configuring Puppet Server and connecting Puppet Agent nodes with SSL/CA signing.
- [Advanced-Puppet-Commands.md](./Commands/Advanced-Puppet-Commands.md) — CLI commands for Puppet Server, `puppetserver ca`, `puppet agent`, and module management.

### Practicals
- [03-Puppet-Module-and-Web-Server.md](./Practicals/03-Puppet-Module-and-Web-Server.md) — **Practical 04:** Create and deploy a custom Puppet web server module.
- [04-Puppet-Master-Agent-and-Dynamic-Config.md](./Practicals/04-Puppet-Master-Agent-and-Dynamic-Config.md) — **Practicals 05 & 06:** Configure Master-Agent architecture and use Facter + templates.

### Manifests & Custom Module (`webserver`)
- [site.pp](./manifests/site.pp) — Main site manifest classifying nodes with the `webserver` module.
- [init.pp](./modules/webserver/manifests/init.pp) — Main class definition for the `webserver` module.
- [banner.pp](./modules/webserver/functions/banner.pp) — Custom Puppet function generating a dynamic banner.
- [index.html.epp](./modules/webserver/templates/index.html.epp) — Dynamic EPP HTML template using Facter facts and class parameters.
