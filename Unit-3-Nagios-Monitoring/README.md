# Unit 3 — Nagios Monitoring

Continuous infrastructure and application monitoring using Nagios Core, covering Nagios architecture, soft/hard alert states, host & service checks, web UI administration, and custom Bash/Python monitoring plugins.

---

## Directory Structure & Files

### Learnings
- [01-Continuous-Monitoring-and-Nagios.md](./Learnings/01-Continuous-Monitoring-and-Nagios.md) — Continuous monitoring concepts, Nagios features, plugins, and soft vs. hard states.
- [02-Nagios-Architecture-and-Web-Interface.md](./Learnings/02-Nagios-Architecture-and-Web-Interface.md) — Nagios Core architecture, host/service definitions, downtimes, comments, and Web UI workflows.

### Installation & Commands
- [Nagios-Installation-Overview.md](./Installation/Nagios-Installation-Overview.md) — Installing Nagios Core and prerequisites via package managers or source compilation.
- [Nagios-Commands.md](./Commands/Nagios-Commands.md) — CLI utilities for config verification (`nagios -v`), plugin execution, and service management.

### Practicals
- [07-Install-Nagios-and-Monitor-Web-Server.md](./Practicals/07-Install-Nagios-and-Monitor-Web-Server.md) — **Practicals 07 & 09:** Install Nagios Core and monitor Apache/Nginx web servers.
- [08-Custom-Nagios-Plugin.md](./Practicals/08-Custom-Nagios-Plugin.md) — **Practical 08:** Build and register custom Bash and Python monitoring plugins.
- [10-Nagios-Web-Interface-and-Application.md](./Practicals/10-Nagios-Web-Interface-and-Application.md) — **Practical 10:** Deploy a sample web app and monitor hosts, services, and alerts via the Nagios Web UI.

### Monitoring Configurations & Plugins
- [webserver-monitoring.cfg](./configs/webserver-monitoring.cfg) — Nagios host, command, and service configuration definitions for web server monitoring.
- [check_app_health.py](./configs/plugins/check_app_health.py) — Python Nagios plugin checking HTTP endpoint health and response codes.
- [check_custom_disk.sh](./configs/plugins/check_custom_disk.sh) — Bash Nagios plugin checking disk usage against warning and critical thresholds.
