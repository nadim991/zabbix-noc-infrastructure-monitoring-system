# Incident Report: RHEL-Production-Server Unreachable & Recovery (`INC-2026-001`)

**Date:** December 14, 2026  
**Status:** Resolved  
**Severity:** Average (Availability Impact)  
**Monitoring Stack:** Zabbix 7.0.32 LTS (`192.168.159.130`) on Ubuntu Server 24.04.5 LTS  
**Target Host:** `RHEL-Production-Server` (`192.168.159.131:10050`)  
**Prepared By:** MD. Nadim Mahamud  

---

## Executive Summary

On December 14, 2026, Zabbix 7.0.32 LTS flagged `RHEL-Production-Server` (`192.168.159.131`) as unavailable after agent polling failed for more than three minutes (`06:59:52 AM`). The event was triggered during a controlled outage simulation in VMware Workstation to verify alert detection, host restart visibility, and automatic recovery behavior. Once the virtual machine was powered back on and `zabbix-agent` reconnected, the incident automatically moved to `RESOLVED` at `07:04:52 AM` after a total downtime window of 5 minutes.

---

## System Baseline Before the Outage

Prior to the test outage, `RHEL-Production-Server` was reporting healthy telemetry across CPU, memory, storage, and network interfaces:

* **Agent Status:** Enabled with green `ZBX` availability, collecting 82 active items across 18 graphs
* **CPU & Load:** 2 CPUs, 1-minute load average at `0.06885`, and CPU user time around `1.027%`
* **Memory & Swap:** `1.63 GB` total memory (`339.48 MB` available) and `2.01 GB` swap space
* **Filesystems (`xfs`):** `/` at `6.39 GB` used out of `50.6 GB` (`12.63%`), `/boot` at `15.11%`, and `/home` at `2.62%`
* **Network (`ens160`):** Roughly `2.9 Kbps` inbound (`3.08 Kbps` average) and `3.9 Kbps` outbound (`4.06 Kbps` average) with zero packet errors or drops

---

## Timeline of Events

* **06:56 AM (approx.):** `RHEL-Production-Server` (`192.168.159.131`) was powered down in VMware Workstation as part of a planned availability test, halting responses on TCP port `10050`.
* **06:59:52 AM:** Zabbix Server triggered a `PROBLEM` event (`Linux: Zabbix agent is not available (for 3m)`), and the host's `ZBX` availability indicator turned red in the Hosts overview.
* **07:04:33 AM:** The RHEL virtual machine finished booting back up, generating a `Warning` notice (`Linux: RHEL-Production-Server has been restarted (uptime < 10m)`).
* **07:04:52 AM:** Zabbix Agent resumed communication with Zabbix Server (`192.168.159.130`), and the availability alert automatically resolved with a recorded duration of `5m`.

---

## Root Cause Analysis

The outage was caused by an intentional shutdown of the `RHEL-Production-Server` virtual machine during a lab test designed to validate how Zabbix detects agent loss and recovers once the host comes back online. Because the VM was offline, Zabbix Server could not reach the agent over TCP port `10050`, resulting in a `PROBLEM` trigger after the 3-minute threshold was exceeded.

---

## Impact & Resolution

* **Impact:** Live host metrics (CPU, memory, disk I/O, and `ens160` traffic) paused for 5 minutes while the VM was offline. No application data loss or lingering service faults occurred.
* **Resolution:** Verified the active `PROBLEM` entry in **Monitoring → Problems**, restored power to the RHEL VM in VMware Workstation, confirmed the automatic `RESOLVED` transition at `07:04:52 AM`, and checked that graphs resumed updating normally.

---

## Preventive & Next-Step Improvements

* **Add ICMP Ping Monitoring:** Pair the Zabbix Agent template with an ICMP ping check so on-call engineers can immediately tell whether a host is completely unreachable over the network or only the Zabbix agent service stopped.
* **Enable Real-Time Notifications:** Connect email, Slack, or webhook alert media in Zabbix so availability incidents reach responders right away rather than relying solely on dashboard checks.
* **Standardize Runbooks:** Keep clear recovery steps tied to specific triggers so routine reboots and unexpected crashes are handled consistently.
*