# PROJECT-STATUS.md
# SOC MONITORING LAB – CURRENT PROJECT STATE

Last Updated: 2026-11-28

Repository:
https://github.com/Azynora/SOC-Monitoring-Lab

---

# 1. CURRENT PROJECT SUMMARY

Project:
SOC Monitoring Lab

Host:
Windows 11 Home.

Virtualization:
VMware Workstation.

Current Main VM:
wazuh-server.

Current Main Platform:
Wazuh 4.14.10 All-in-One.

Current Overall Status:

PHASE 01: COMPLETED AND PUBLISHED.

PHASE 02: COMPLETED AND VERIFIED (Ready to publish to GitHub).

PHASE 03: NOT STARTED (Next phase after Phase 02 Git push).

All Phase 02 services, listening ports, Windows-to-VM connectivity, Dashboard login, and admin credential rotation have been verified with evidence.

---

# 2. VERIFIED HOST ENVIRONMENT

| Component | Recorded Configuration |
|---|---|
| Host OS | Windows 11 Home |
| CPU | Intel Core i5-12500H |
| Physical RAM | 16 GB |
| Available SSD at project preparation | Approximately 150 GB |
| Hypervisor | VMware Workstation |

The SSD availability is a previously recorded estimate, not a current measurement.

Recheck before creating additional VMs.

---

# 3. MAIN VM CONFIGURATION

VM Name:

wazuh-server

| Component | Recorded Value |
|---|---|
| OS | Ubuntu Server 24.04 LTS |
| CPU | 4 vCPU |
| RAM | 8 GB |
| Virtual Disk | 80 GB |
| Root Logical Volume | Approximately 69 GiB |
| Username | socadmin |
| Hostname | wazuh-server |

Storage:

- Physical Volume: `/dev/sda3`
- Volume Group: `ubuntu-vg`
- Logical Volume: `ubuntu-lv`
- Root filesystem: ext4
- Root filesystem size after expansion: approximately 68 GiB.

The LVM expansion was performed successfully using:

```bash
sudo lvextend -r -L +30G /dev/ubuntu-vg/ubuntu-lv
```

Recorded post-expansion output:

```text
Size of logical volume ubuntu-vg/ubuntu-lv changed
from <39.00 GiB to <69.00 GiB.

Logical volume successfully resized.
```

This operation is completed.

Do not repeat it without a technical reason.

---

# 4. NETWORK CONFIGURATION

Configured VMware networks:

| Network | Type | Subnet | Verified Host/Guest IP |
|---|---|---|---|
| VMnet1 | Host-only | 192.168.179.0/24 | Host: `192.168.179.1` / Guest (`ens33`): `192.168.179.10/24` |
| VMnet8 | NAT | 192.168.253.0/24 | Guest (`ens34`): `192.168.253.129/24` |

Verified via `ip -br -4 addr` on `wazuh-server` and `Test-NetConnection 192.168.179.10 -Port 443` on Windows 11 (`TcpTestSucceeded : True` via `VMware Network Adapter VMnet1`).

---

# 5. PHASE 01 – INFRASTRUCTURE SETUP

Status:

COMPLETED AND PUBLISHED.

GitHub evidence:

https://github.com/Azynora/SOC-Monitoring-Lab/tree/main/evidence/phase-01-infrastructure

Completed work:

- VMware Workstation preparation.
- Virtual machine creation.
- Ubuntu Server installation.
- Hostname configuration.
- Network configuration.
- Initial system preparation.
- Infrastructure documentation.
- Evidence collection.
- GitHub publication.

Do not repeat Phase 01 unless a specific infrastructure problem is discovered.

---

# 6. PHASE 02 – WAZUH SIEM DEPLOYMENT

Current Status:

IN PROGRESS.

## 6.1. Step 01 – Pre-deployment Assessment

Status: COMPLETED.

## 6.2. Step 02 – Storage Optimization

Status: COMPLETED.

Verified:
- Physical Volume.
- Volume Group.
- Logical Volume.
- Root filesystem.
- LVM expansion.

Root Logical Volume:
Approximately 69 GiB.

## 6.3. Step 03 – System Preparation

Status: COMPLETED.

Previously performed checks include:

- Ubuntu package updates.
- Dependencies installation.
- DNS resolution.
- Wazuh repository HTTPS connectivity.
- System time synchronization.
- Package version verification.
- System readiness.

Dependencies included:

```text
curl
ca-certificates
gnupg
apt-transport-https
lsb-release
jq
unzip
```

Previously recorded evidence directory:

```text
evidence/
└── phase-02-wazuh-deployment/
    └── 03-system-preparation/
        ├── 01-ubuntu-system-update.png
        ├── 02-reboot-requirement-check.png
        ├── 03-dependencies-installation.png
        ├── 04-package-version-verification.png
        ├── 05-wazuh-dns-resolution.png
        ├── 06-wazuh-repository-https.png
        └── 07-system-time-synchronization.png
```

The filenames represent the recorded evidence organization plan. Verify actual files in the repository before assuming every file exists.

## 6.4. Step 04 – Wazuh Installation

Status: INSTALLATION COMPLETED; OPERATIONAL VALIDATION PENDING.

Wazuh version:

```text
4.14.10
```

Filebeat version recorded during installation preparation:

```text
7.10.2-*
```

Installation directory:

```bash
/home/socadmin/wazuh-installation
```

Installation script:

```text
wazuh-install.sh
```

Installation command:

```bash
sudo bash ./wazuh-install.sh -a
```

The installation assistant eventually reported:

```text
INFO: Installation finished.
```

The installation output also displayed generated admin credentials.

Do not reproduce or publish those credentials.

A screenshot containing the admin password was shared during troubleshooting. Treat that credential as exposed and rotate it after Dashboard access is restored.

Do not put the password in:
- PROJECT-STATUS.md.
- README.md.
- GitHub commits.
- Screenshots.
- Reports.
- Chat messages.

---

# 7. DASHBOARD LOGIN & SERVICE VALIDATION (RESOLVED)

Status:

RESOLVED AND VERIFIED.

## 7.1. Root Cause Analysis (RCA)

- Network connectivity (`Test-NetConnection 192.168.179.10 -Port 443` -> `True`) and all 4 backend services (`wazuh-indexer`, `wazuh-manager`, `wazuh-dashboard`, `filebeat`) were confirmed `active (running)`.
- All 10 critical Wazuh Manager daemons (`wazuh-control status`) and listening ports (`443`, `9200`, `9300`, `1514`, `1515`, `55000`) were confirmed `running` / `LISTEN`.
- Initial login error (`Invalid username or password`) was caused by credential copy/paste mismatch.
- Resolved by inspecting `wazuh-install-files.tar` (`wazuh-install-files/wazuh-passwords.txt`), verifying original login, and rotating the exposed `admin` credential using the official tool:
  ```bash
  sudo /usr/share/wazuh-indexer/plugins/opensearch-security/tools/wazuh-passwords-tool.sh -u admin -p '<REDACTED>'
  ```
- Re-authentication on `https://192.168.179.10` with the new password succeeded and loaded the Wazuh Dashboard Overview.

---

# 8. PHASE 02 EVIDENCE INVENTORY (VERIFIED ON DISK)

Actual evidence structure in `evidence/phase-02-wazuh-deployment/`:

```text
evidence/phase-02-wazuh-deployment/
├── 01-pre-deploy-assessment/
│   ├── 01-vm-snapshot.png
│   ├── 02-system-server.png
│   ├── 03-cpu-ram-verify.png
│   ├── 04-network-routingg-verify.png
│   ├── 05-dns-internet-ntp-verify.png
│   └── 06-ssh-firewall-verify.png
├── 02-storage-optimization/
│   ├── 01-before-expansion.png
│   └── 02-after-expansion.png
├── 03-system-preparation/
│   ├── 01-update-dependence-install.png
│   ├── 02-check-version-packages.png
│   ├── 03-check-dns-wazuh.png
│   └── 04-check-https-wazuh.png
├── 04-wazuh-install/
│   ├── 01-vm-snapshot.png
│   ├── 02-check-install-wazuh.png
│   ├── 03-setup-bash-wazuh.png
│   └── 04-login-first-host-windows.png
└── 05-service-validation/
    ├── 01-wazuh-indexer-status.png
    ├── 02-wazuh-manager-status.png
    ├── 03-wazuh-dashboard-status.png
    ├── 04-filebeat-status.png
    ├── 05-wazuh-services-active-loop.png
    └── 06-wazuh-daemons-and-ports.png
```

Security audit confirmed: No `wazuh-passwords.txt`, `.tar` archives, or plaintext admin credentials exist in the Git working tree.

---

# 9. PHASE 02 ACCEPTANCE CRITERIA

| Requirement | Expected Status | Actual Verification |
|---|---|---|
| Wazuh Indexer | Active | VERIFIED (`active (running)`, PID 1087) |
| Wazuh Manager | Active | VERIFIED (`active (running)`) |
| Wazuh Dashboard | Active | VERIFIED (`active (running)`, PID 855) |
| Filebeat | Active | VERIFIED (`active (running)`, PID 1050) |
| Manager daemons | Verified | VERIFIED (10 core daemons running) |
| Listening ports | Verified | VERIFIED (443, 9200, 9300, 1514, 1515, 55000) |
| Windows TCP 443 | Successful | VERIFIED (`TcpTestSucceeded : True`) |
| Dashboard login | Successful | VERIFIED (`https://192.168.179.10` Overview) |
| Credential rotation | Secured | VERIFIED (`wazuh-passwords-tool.sh` completed) |
| Evidence | Collected and reviewed | VERIFIED (All 22 screenshots audited on disk) |

---

# 10. PHASE 03 – NEXT PLANNED PHASE

Status:

NOT STARTED.

Name:

ENDPOINT INTEGRATION.

Planned objectives:

- Assess available resources.
- Design the endpoint topology.
- Create an Ubuntu Endpoint VM.
- Install Wazuh Agent.
- Register the Agent with Wazuh Manager.
- Verify Agent communication.
- Verify log transmission.
- Document the endpoint.

Do not start this Phase until Phase 02 is verified.

---

# 11. CURRENT TASK CHECKLIST

## Immediate tasks

- [x] Obtain current IP addresses using `ip -br -4 addr`.
- [x] Identify the actual VMnet1 IP (`192.168.179.10`).
- [x] Test Windows TCP 443 connectivity (`TcpTestSucceeded : True`).
- [x] Check `wazuh-indexer` (`active (running)`).
- [x] Check `wazuh-manager` (`active (running)`).
- [x] Check `wazuh-dashboard` (`active (running)`).
- [x] Check `filebeat` (`active (running)`).
- [x] Check Wazuh Manager daemons (`wazuh-control status`).
- [x] Check listening ports (`ss -lntup`).
- [x] Resolve the actual Dashboard login issue.
- [x] Verify successful Dashboard login.
- [x] Rotate exposed admin credentials (`wazuh-passwords-tool.sh`).
- [x] Collect and review service validation evidence.
- [x] Update Phase 02 documentation (`reports/phase-02-wazuh-deployment.md`, `docs/04-deployment-guide.md`).
- [x] Verify Phase 02 acceptance criteria.
- [ ] Commit and push Phase 02 to GitHub.

## Deferred tasks

- [ ] Phase 03 – Endpoint Integration.
- [ ] Phase 04 – Security Monitoring.
- [ ] Phase 05 – Threat Detection Engineering.
- [ ] Phase 06 – Incident Investigation.
- [ ] Phase 07 – SOC Automation.
- [ ] Phase 08 – Final Assessment & Portfolio.

---

# 12. PROJECT UPDATE RULES

After every completed technical activity:

1. Record the actual action.
2. Record the actual result.
3. Record any configuration change.
4. Record any discovered problem.
5. Record the verification evidence.
6. Record evidence filenames.
7. Update the current status.
8. Define the next approved action.

Do not mark work as VERIFIED without evidence.

Do not mark work as PUBLISHED without confirming GitHub publication.

Do not fabricate missing information.

If new information contradicts this document, investigate and update the document with the verified result.

---

# 13. INSTRUCTIONS FOR RESUMING THE PROJECT

Before giving the next implementation instructions:

1. Read GEMINI.md.
2. Read PROJECT-ROADMAP.md.
3. Read this PROJECT-STATUS.md.
4. Inspect the current project repository if available.
5. Confirm the current task and its prerequisites.

Start from:

PHASE 02 – STEP 05: SERVICE VALIDATION.

First request the actual output of:

```bash
ip -br -4 addr
```

Then verify Windows connectivity to TCP 443.

Proceed one logical troubleshooting step at a time.

Do not reinstall Wazuh.

Do not start Phase 03.

Do not change the established architecture without approval.

END OF PROJECT-STATUS.md