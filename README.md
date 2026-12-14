# Mini NOC Monitoring System with Zabbix 7.0 LTS

A hands-on Network Operations Center (NOC) infrastructure monitoring lab built in **VMware Workstation**. It monitors a **Red Hat Enterprise Linux (RHEL)** target host (`192.168.159.131`) from a centralized **Ubuntu Server 24.04.5 LTS** monitoring node (`192.168.159.130`) running **Zabbix 7.0.32 LTS**, **Apache**, and **MySQL**, complete with live resource telemetry, simulated outage alerting (`PROBLEM`), automatic recovery (`RESOLVED`), and a formal **Incident Report**.

---

## Architecture Overview

| Component | Role | OS / Platform | IP Address | Key Details |
| :--- | :--- | :--- | :--- | :--- |
| **Zabbix Server & Frontend** | Monitoring Engine, Database & Web UI | Ubuntu Server 24.04.5 LTS | `192.168.159.130` | Zabbix 7.0.32 LTS, MySQL, Apache, Web UI at `/zabbix` |
| **Monitored Target Host** | Production-style Linux Host with Zabbix Agent | Red Hat Enterprise Linux (RHEL) | `192.168.159.131` | `Linux by Zabbix agent` template, TCP port `10050` |
| **Hypervisor** | Virtualization Environment | VMware Workstation | Host Network (`192.168.159.x`) | Isolated lab topology for telemetry & outage testing |

---

## Key Features Implemented

* **Centralized Monitoring Stack:** Deployed Zabbix 7.0.32 LTS on Ubuntu Server with MySQL schema initialization, `DBPassword` configuration, and Apache frontend access.
* **Agent-Based Host Telemetry:** Installed and configured `zabbix-agent` on `RHEL-Production-Server` (`192.168.159.131:10050`) with firewall rules allowing TCP `10050` and linked the `Linux by Zabbix agent` template (82 items and 18 graphs).
* **System, Storage & Network Visibility:** Tracked CPU load and utilization, memory (`1.63 GB`) and swap (`2.01 GB`), filesystem usage (`/`, `/boot`, `/home`), and `ens160` network traffic (`Bits received` / `Bits sent` and packet error counters).
* **Outage Simulation & Auto-Recovery:** Tested availability alerting (`Linux: Zabbix agent is not available (for 3m)` transitioning to `PROBLEM` and `ZBX` turning red), verified host reboot detection (`uptime < 10m`), and confirmed automatic `RESOLVED` recovery after a 5-minute test window.
* **Incident Documentation:** Logged full timeline, root cause analysis (RCA), and resolution steps in [INCIDENT_REPORT.md](./INCIDENT_REPORT.md).

---

## Screenshots & Verification

Place your captured screenshots inside a `screenshots/` directory at the root of the repository using these filenames:

### 1. Host Availability & Active Monitoring
* **File:** `screenshots/01-hosts-overview.png`
* **Summary:** Shows `RHEL-Production-Server` (`192.168.159.131:10050`) enabled with green `ZBX` availability, `Latest data 82`, and `Graphs 18`.

![Hosts Overview](screenshots/01-hosts-overview.png)

### 2. System Performance, Memory & Storage
* **Files:** `screenshots/02-system-performance.png`, `screenshots/03-memory-filesystems.png`
* **Summary:** Displays CPU load/usage (`2` CPUs, `1m` load avg `0.06885`), memory (`1.63 GB` total / `339.48 MB` available), swap (`2.01 GB`), and filesystem utilization across `/`, `/boot`, and `/home`.

![System Performance](screenshots/02-system-performance.png)
![Memory and Filesystems](screenshots/03-memory-filesystems.png)

### 3. Network Interface (`ens160`) & Disk I/O
* **File:** `screenshots/04-network-disk.png`
* **Summary:** Captures `ens160` inbound/outbound traffic (`2.9 Kbps` received / `3.9 Kbps` sent with `0` errors) alongside `nvme0n1` disk utilization and queue metrics.

![Network and Disk Telemetry](screenshots/04-network-disk.png)

### 4. Outage Alert (`PROBLEM`) & Recovery (`RESOLVED`)
* **Files:** `screenshots/05-problem-alert.png`, `screenshots/06-incident-resolved.png`
* **Summary:** Shows `Linux: Zabbix agent is not available (for 3m)` triggering `PROBLEM` at `06:59:52 AM`, followed by host restart (`07:04:33 AM`) and `RESOLVED` status (`5m` duration) at `07:04:52 AM`.

![Problem Alert](screenshots/05-problem-alert.png)
![Incident Resolved](screenshots/06-incident-resolved.png)

---

## Incident Report

Detailed event timeline, root cause analysis, and preventive recommendations are available in [INCIDENT_REPORT.md](./INCIDENT_REPORT.md).

---

## Future Improvements

* Add an **ICMP Ping** check alongside the Zabbix Agent template to separate network reachability faults from agent service issues.
* Integrate email, Slack, or webhook notifications for real-time on-call escalation.
* Export periodic executive health and availability summaries for reporting workflows.
*