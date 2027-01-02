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
| [SSH Access](https://github.com/luuvasara/mos-ssh-access) | plugin | SSH keys for root, and login with the password switched off without locking yourself out |
| [Log Keeper](https://github.com/luuvasara/mos-log-keeper) | plugin | Persistent logs and remote syslog: keeps the server's logs after a reboot or crash, and can send them to a syslog server |
| [Disk Health](https://github.com/luuvasara/mos-disk-health) | plugin | Keeps the history of the disk health counters (SMART) and shows what grows |
| [VM Import](https://github.com/luuvasara/mos-vm-import) | plugin | Brings Unraid's virtual machine definitions over to MOS |
| [QNAP Expansion](https://github.com/luuvasara/mos-qnap-expansion) | plugin | For a QNAP TL-D1600S enclosure: which drive is in which bay, and checks of the card and its links |
| [App Finder](https://github.com/luuvasara/mos-app-finder) | plugin | Finds an app in any known list, not only the ones on, and switches that list on after a question |
| [Pool Guard](https://github.com/luuvasara/mos-pool-guard) | plugin | Keeps writes out of the folder of a missing pool, and warns with the apps that use it |
| [LAN Bridge](https://github.com/luuvasara/mos-lan-bridge) | plugin | Lets the server and its containers on br0 reach each other, on a bridge network on br0 |
| [History](https://github.com/luuvasara/mos-history) | plugin | Graphs of temperatures, load, UPS and pools over time |
| [Time Machine](https://github.com/luuvasara/mos-time-machine) | plugin | Test version: backs up Macs to a share on this server |
| [Import](https://github.com/luuvasara/mos-array-import) | plugin | Takes over an Unraid array and pools without formatting a disk |
| [VM Shutdown](https://github.com/luuvasara/mos-vm-shutdown) | plugin | Asks virtual machines to shut down before the server does |
| [DiskSpeed](https://github.com/jbartlett777/DiskSpeed) | app, by jbartlett777 | Measures the read speed of each disk from its start to its end and keeps the results |

DiskSpeed runs privileged and sends disk models to its author's drive database. Its template says what is sent and when.

## plugin-notices.json

Warnings about installed plugins, read by [Server Checkup](https://github.com/luuvasara/mos-server-checkup). It only
warns; nothing is removed, blocked or updated on anyone's server.

```json
{
  "schema": 1,
  "serial": 2,
  "updated": "2026-12-30",
  "entries": [
    {
      "id": "example-fault",
      "repository": "https://git.example.org/someone/some-plugin",
      "affected": { "upto": "2026.1201.1" },
      "state": "vulnerable",
      "date": "2026-12-30",
      "reason": "What happens, in one or two sentences.",
      "source": "https://git.example.org/someone/some-plugin/issues/1",
      "instead": "What to do.",
      "fixed": "2026.1202.1",
      "when": { "docker_network": "ipvlan" }
    }
  ]
}
```

- `serial` grows with every change. A list with a smaller one than a server already holds is not taken.
- `repository`: the exact https address of one repository, no wildcards. Capitals, `.git` and a slash at the end do not matter.
- `affected`: `{"all": true}`, or `from`, `upto` or both (included; numbers with dots).
- `state`: `outdated`, `vulnerable` or `rogue`.
- `fixed` and `when` may be left out. The only condition is a Docker network of kind `ipvlan` or `macvlan`.
- `source` is a public https page that shows the fact. An entry with an unknown field is not used.
- At most 256 KiB and 1000 entries.
