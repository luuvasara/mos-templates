# MOS templates by luuvasara

Plugins and Docker app templates for [MOS](https://docs.mos-official.net/), the Modular Operating System for servers and homelabs, as a [MOS Hub](https://docs.mos-official.net/docs/MOS-Hub/Creating-Your-Own-MOS-Hub-Repository) repository.

To add it in MOS, open Settings, System Configuration, MOS Hub Settings and enter https://github.com/luuvasara/mos-templates

| Entry | Type | What it does |
|---|---|---|
| [MCP Server](https://github.com/luuvasara/mos-mcp) | plugin | MCP server: lets an LLM or AI assistant of your choice ask MOS what is going on |
| [Mover](https://github.com/luuvasara/mos-mover) | plugin | Moves folders from one storage pool to another, by schedule or by hand |
| [Lookout](https://github.com/luuvasara/mos-lookout) | plugin | Log checker: finds known errors in the server's logs and says what each means and what to check |
| [CVE Lens](https://github.com/luuvasara/mos-cve-lens) | plugin | Vulnerability scanner: finds known CVEs in Docker images and the MOS system with Trivy |
| [Disk Activity](https://github.com/luuvasara/mos-disk-activity) | plugin | Shows which container, virtual machine or program keeps a disk busy or awake |
| [Apprise Notifications](https://github.com/luuvasara/mos-apprise) | plugin | Sends MOS notifications to Telegram, email, ntfy, Discord and more than a hundred other services |
| [User Scripts Import](https://github.com/luuvasara/mos-userscripts) | plugin | Turns a copy of Unraid's User Scripts folder into cron jobs on MOS |
| [Feature Preview](https://github.com/luuvasara/mos-feature-preview) | plugin | Our proposed changes to MOS, before they are merged, behind one switch; for MOS 0.6.4 |
| [Synology Hardware](https://github.com/luuvasara/mos-synology-hardware) | plugin | For a Synology DS2415+ NAS with DX1215 expansion unit: which disk is in which drive bay, bay LED blink, fan state and temperatures |
| [System Tuning](https://github.com/luuvasara/mos-system-tuning) | plugin | Sets the ZFS cache's memory limit, kernel values and kernel modules loaded at start |
| [Dynamic DNS](https://github.com/luuvasara/mos-ddns) | plugin | DDNS (dynamic DNS): keeps a DNS name pointing at the server's changing public address, with ddns-updater |
| [Server Checkup](https://github.com/luuvasara/mos-server-checkup) | plugin | Health monitoring and alerts: disks (SMART), ZFS and Btrfs pools, containers, cron jobs, UPS monitoring, and settings that cause trouble later |
| [Scrub and Self-Test](https://github.com/luuvasara/mos-scrub-self-test) | plugin | Scheduled ZFS scrubs and disk self-tests (SMART), one at a time, with a notification when something is wrong |
| [Power Schedule](https://github.com/luuvasara/mos-power-schedule) | plugin | Scheduled shutdown and wake-up by the hardware clock or wake-on-LAN |
| [Certificates](https://github.com/luuvasara/mos-certificates) | plugin | Your own HTTPS certificate for the MOS web page, or one with every name of the server |
| [DiskSpeed](https://github.com/jbartlett777/DiskSpeed) | app, by jbartlett777 | Measures the read speed of each disk from its start to its end and keeps the results |

DiskSpeed runs privileged and sends disk models to its author's drive database. Its template says what is sent and when.
