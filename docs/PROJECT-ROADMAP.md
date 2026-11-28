# PROJECT-ROADMAP.md
# SOC MONITORING LAB – MASTER IMPLEMENTATION ROADMAP

## 1. PROJECT OVERVIEW

Project Name:
SOC Monitoring Lab

GitHub:
https://github.com/Azynora/SOC-Monitoring-Lab

Host Environment:
Windows 11 Home + VMware Workstation.

Core Platform:
Wazuh SIEM.

Project Type:
Practical Blue Team / SOC Operations Training and Portfolio.

Main Objective:

Build a reproducible SOC Monitoring environment that demonstrates infrastructure deployment, security monitoring, detection engineering, incident investigation, and security automation.

The roadmap contains eight implementation phases.

Important:
This roadmap defines the intended direction. It does not mean all phases are approved for immediate implementation.

Complete and verify each phase before proceeding.

---

## 2. PHASE OVERVIEW

| Phase | Name | Main Outcome |
|---|---|---|
| 01 | Infrastructure Setup | Functional virtual infrastructure |
| 02 | SIEM Deployment | Operational Wazuh platform |
| 03 | Endpoint Integration | Connected and monitored endpoints |
| 04 | Security Monitoring | Working security monitoring use cases |
| 05 | Threat Detection Engineering | Custom and validated detection rules |
| 06 | Incident Investigation | Documented investigation cases |
| 07 | SOC Automation | Automated security workflows |
| 08 | Final Assessment & Portfolio | Complete technical portfolio |

---

# PHASE 01 – INFRASTRUCTURE SETUP

Status: COMPLETED AND PUBLISHED

## Objectives

Establish the virtual infrastructure for the SOC Lab.

## Scope

- Windows 11 Home host.
- VMware Workstation.
- Ubuntu Server 24.04 LTS.
- VM creation.
- Virtual CPU and RAM allocation.
- Virtual disk configuration.
- VMnet1 Host-only networking.
- VMnet8 NAT networking.
- Hostname configuration.
- Static and dynamic IP configuration.
- Initial Linux administration.

## Expected Outputs

- Functional `wazuh-server` VM.
- Verified Ubuntu installation.
- Documented network architecture.
- Verified virtual disk configuration.
- Infrastructure evidence.

## Evidence

GitHub:

https://github.com/Azynora/SOC-Monitoring-Lab/tree/main/evidence/phase-01-infrastructure

## Acceptance Criteria

- Ubuntu Server boots successfully.
- Hostname is correct.
- Network interfaces are identified.
- Network configuration is documented.
- VMware configuration is documented.
- Evidence is published.

---

# PHASE 02 – SIEM DEPLOYMENT

Status: IN PROGRESS

## Objectives

Deploy and validate the central SIEM platform.

## Technology

- Ubuntu Server 24.04 LTS.
- Wazuh 4.14.10.
- Wazuh Indexer.
- Wazuh Manager.
- Wazuh Dashboard.
- Filebeat.

## Step 01 – Pre-deployment Assessment

Review:
- CPU.
- RAM.
- Disk.
- Network.
- OS.
- Dependencies.
- Internet connectivity.

Status: COMPLETED.

## Step 02 – Storage Optimization

Review and optimize:
- Physical Volume.
- Volume Group.
- Logical Volume.
- Root filesystem.

Status: COMPLETED.

Root Logical Volume:
Approximately 69 GiB.

## Step 03 – System Preparation

Prepare Ubuntu:
- Package updates.
- Dependencies.
- DNS verification.
- HTTPS repository connectivity.
- Time synchronization.
- System readiness.

Status: COMPLETED.

## Step 04 – Wazuh Installation

Install the Wazuh All-in-One platform.

Components:
- Indexer.
- Manager.
- Dashboard.
- Filebeat.

Installation assistant reported:

`INFO: Installation finished.`

Status: COMPLETED, subject to operational validation.

## Step 05 – Service Validation

Verify:
- Wazuh Indexer.
- Wazuh Manager.
- Wazuh Dashboard.
- Filebeat.
- Manager daemons.
- Listening ports.
- Service logs.

Status: IN PROGRESS.

## Step 06 – Dashboard Verification

Verify:
- Windows-to-VM connectivity.
- TCP 443.
- Dashboard accessibility.
- Authentication.
- Indexer connectivity.
- Dashboard functionality.

Status: NOT VERIFIED.

## Expected Outputs

- Operational Wazuh All-in-One platform.
- Accessible Wazuh Dashboard.
- Validated services.
- Documented architecture.
- Installation and validation evidence.

## Acceptance Criteria

All critical components must be operational.

Dashboard login must succeed.

Indexer connectivity must be confirmed.

No unresolved critical installation errors may remain.

Do not begin Phase 03 before these conditions are satisfied.

---

# PHASE 03 – ENDPOINT INTEGRATION

Status: NOT STARTED

## Objectives

Connect monitored endpoints to the Wazuh Manager.

## Planned Scope

1. Design endpoint architecture.
2. Assess available host resources.
3. Create Ubuntu Endpoint VM.
4. Install Ubuntu Server.
5. Configure network connectivity.
6. Install Wazuh Agent.
7. Configure Agent enrollment.
8. Register the Agent with Wazuh Manager.
9. Verify Agent connection.
10. Verify event transmission.
11. Document the configuration.

## Learning Objectives

Understand:
- Wazuh Agent architecture.
- Agent enrollment.
- Agent authentication.
- Agent-to-Manager communication.
- Agent groups.
- Agent status.
- Endpoint log collection.

## Expected Outputs

- At least one connected Ubuntu Endpoint.
- Verified Wazuh Agent.
- Visible Endpoint in Wazuh Dashboard.
- Evidence of successful event transmission.

## Acceptance Criteria

- Agent is registered.
- Agent status is active.
- Manager receives endpoint events.
- Events can be inspected in the platform.
- Configuration and evidence are documented.

Resource allocation must be reviewed before creating the VM.

---

# PHASE 04 – SECURITY MONITORING

Status: NOT STARTED

## Objectives

Develop practical endpoint monitoring capabilities.

## Planned Monitoring Use Cases

### 01. Authentication Monitoring

Monitor:
- Successful SSH authentication.
- Failed SSH authentication.
- Authentication failures.
- User authentication activity.

### 02. Privileged Activity Monitoring

Monitor:
- sudo activity.
- Privileged commands.
- Administrative actions.

### 03. File Integrity Monitoring

Monitor:
- Changes to selected system files.
- File modifications.
- File creation.
- File deletion.
- Integrity monitoring alerts.

### 04. Account Monitoring

Monitor:
- User creation.
- User modification.
- Account changes.
- Group membership changes.

### 05. Process Monitoring

Monitor selected process activity and identify suspicious behavior through controlled lab scenarios.

### 06. System Monitoring

Monitor:
- Service changes.
- System configuration.
- Relevant operating system events.

## Learning Objectives

Understand:
- Log sources.
- Event collection.
- Event normalization.
- Detection rules.
- Security event classification.
- Monitoring coverage.

## Expected Outputs

- Multiple working monitoring use cases.
- Documented log sources.
- Verified alerts.
- Monitoring screenshots.
- Technical analysis reports.

## Acceptance Criteria

Each use case must be tested.

The actual collected events must be compared against expected events.

False positives and limitations must be documented.

---

# PHASE 05 – THREAT DETECTION ENGINEERING

Status: NOT STARTED

## Objectives

Develop the ability to understand, create, test, and improve security detections.

## Planned Scope

### Wazuh Detection Rules

Study:
- Rule structure.
- Rule IDs.
- Rule levels.
- Rule groups.
- Rule dependencies.
- Parent and child rules.
- Field matching.
- Frequency and timeframe conditions.
- Rule testing.

### Decoders

Study:
- Decoder structure.
- Log parsing.
- Prematch.
- Regex.
- Extracted fields.
- Parent and child decoders.

### Detection Tuning

Study:
- False positives.
- False negatives.
- Detection specificity.
- Rule thresholds.
- Detection coverage.

### MITRE ATT&CK

Map relevant detections to:
- Tactics.
- Techniques.
- Sub-techniques.
- Data sources.
- Detection opportunities.

Reference:

https://attack.mitre.org/

## Expected Outputs

- Custom Wazuh rules.
- Documented detection logic.
- Test cases.
- Detection validation evidence.
- MITRE ATT&CK mapping.
- Detection tuning reports.

## Acceptance Criteria

Every custom rule must:
- Have a defined purpose.
- Have a reproducible test.
- Generate the expected result.
- Be evaluated for false positives.
- Have documented limitations.

Do not claim detection capability without a successful test.

---

# PHASE 06 – INCIDENT INVESTIGATION

Status: NOT STARTED

## Objectives

Develop practical SOC investigation and incident analysis capabilities.

## Planned Scope

### Alert Triage

Analyze:
- Alert description.
- Timestamp.
- Source.
- Destination.
- User.
- Host.
- Rule ID.
- Severity.
- Related events.

### Event Correlation

Correlate events from:
- Authentication logs.
- System logs.
- Endpoint events.
- Network telemetry.

### Timeline Construction

Build a chronological sequence of relevant events.

### Root Cause Analysis

Determine:
- What happened.
- When it happened.
- Which assets were affected.
- Which accounts were involved.
- What evidence supports the conclusion.
- What remains unknown.

### Incident Response

Document:
- Incident classification.
- Scope.
- Impact.
- Containment considerations.
- Eradication recommendations.
- Recovery considerations.
- Lessons learned.

## Expected Outputs

- Incident investigation reports.
- Event timelines.
- Supporting logs.
- Alert analysis.
- Findings and recommendations.

## Acceptance Criteria

Every investigation must be supported by actual evidence.

Separate confirmed facts from hypotheses.

Do not invent an attack narrative when evidence is insufficient.

---

# PHASE 07 – SOC AUTOMATION

Status: NOT STARTED

## Objectives

Introduce security automation after the monitoring and detection foundation is stable.

## Potential Technology

- n8n.
- Wazuh API.
- Webhooks.
- Notification services.

## Planned Scope

1. Understand the Wazuh API.
2. Understand event-driven workflows.
3. Design alert notification workflows.
4. Implement alert enrichment.
5. Create incident notification workflows.
6. Document automation execution.
7. Validate workflow reliability.
8. Review false triggers and failure conditions.

## Expected Outputs

- Documented workflow diagrams.
- Automation configurations.
- Test execution records.
- Workflow validation evidence.
- Security automation documentation.

## Acceptance Criteria

- Workflow executes as expected.
- Errors are handled.
- Sensitive credentials are protected.
- Results are reproducible.
- Automated actions are documented.

Do not introduce automatic disruptive response actions without explicit approval.

---

# PHASE 08 – FINAL ASSESSMENT & PORTFOLIO

Status: NOT STARTED

## Objectives

Demonstrate the completed technical capabilities through practical end-to-end scenarios.

## Planned Assessment

### Infrastructure

Demonstrate:
- VM architecture.
- Network configuration.
- Server administration.

### SIEM

Demonstrate:
- Wazuh services.
- Agent management.
- Dashboard.
- Log ingestion.

### Detection

Demonstrate:
- Security event generation.
- Detection logic.
- Alert creation.
- Rule analysis.

### Investigation

Demonstrate:
- Alert triage.
- Event correlation.
- Timeline reconstruction.
- Incident report.

### Automation

Demonstrate:
- Workflow execution.
- Notification.
- Alert enrichment.

## Final Deliverables

- Professional README.md.
- Architecture diagrams.
- Phase-based technical documentation.
- Evidence screenshots.
- Configuration samples.
- Custom detection rules.
- Investigation reports.
- Automation workflows.
- Lessons learned.
- Final project summary.

## Final Acceptance Criteria

The project must be reproducible.

All published results must be supported by evidence.

Documentation must distinguish:
- Implemented functionality.
- Tested functionality.
- Known limitations.
- Planned functionality.

---

# 3. GLOBAL PROJECT QUALITY STANDARDS

All phases must follow these principles:

1. Technical correctness.
2. Reproducibility.
3. Evidence-based validation.
4. Clear documentation.
5. Resource awareness.
6. Security-conscious configuration.
7. No fabricated results.
8. No premature phase completion.

---

# 4. ROADMAP GOVERNANCE

PROJECT-ROADMAP.md defines the intended long-term direction.

PROJECT-STATUS.md defines actual implementation progress.

GEMINI.md defines the AI's behavior and execution rules.

When the actual environment differs from the roadmap:
- Record the discrepancy.
- Explain the technical impact.
- Propose a justified adjustment.
- Obtain approval before changing the agreed architecture.

Never modify the roadmap or project scope silently.

END OF PROJECT-ROADMAP.md