# SOC Home Lab — Report 4: Closing the Detection Gap with a Network IDS (Suricata)

**Author:** Ashritha Bollam

**Date:** 16th December 2026

**Project type:** Personal cybersecurity home lab (Security Operations Center simulation)

---

## 1. Overview

In **Report 2**, a network reconnaissance scan (Nmap) against the monitored endpoint went completely undetected. The root cause was identified: Wazuh's host-based agent monitors logs and files on the machine itself, it doesn't inspect raw network traffic. That's a real architectural gap, and in Report 2 I flagged it as a planned next step.

This report documents closing that gap by deploying **Suricata**, a free and open-source Network Intrusion Detection System (NIDS), directly alongside the existing Wazuh setup, and re-testing the exact same scan to see whether visibility actually improved.

---

## 2. What Problem This Solves (Plain-Language Summary)

Think of the monitored endpoint like a house. Wazuh (the SIEM/host agent) is like a security guard standing *inside* the house, watching the doors, the safe, and who logs in. That guard is excellent at noticing if someone picks a lock or tampers with a file inside.

But that guard can't see someone *outside* walking around the house, testing which windows are unlocked, that's a different job entirely. **Suricata is a second guard stationed outside**, watching the actual network traffic hitting the machine, including the kind of "window testing" (port scanning) an attacker does before ever breaking in.

Deploying both together is called **defense in depth**: no single tool sees everything, so real security teams layer multiple tools that each cover a different blind spot.

---

## 3. Deployment Steps

### 3.1 Installation
Suricata was installed directly on the monitored endpoint (`ubuntu-victim`) alongside the existing Wazuh agent:
```
sudo apt update
sudo apt install -y suricata
```

### 3.2 Network Interface Configuration
Suricata needed to be told exactly which network interface to "watch." This required two configuration points:
- `/etc/default/suricata` — the service-level interface setting
- `/etc/suricata/suricata.yaml` — the engine's own `af-packet` interface setting

Both needed to correctly reference the system's real interface name (`enp0s3`), rather than the commonly assumed default (`eth0`), which doesn't exist on this Ubuntu installation. This mismatch initially caused Suricata to start successfully but fail to actually capture any traffic, a subtle failure mode that only revealed itself in the engine's own startup logs.

### 3.3 Rule Updates

This downloaded and loaded the community ("Emerging Threats Open") detection ruleset, 53,695 signatures covering known malware, exploit, and attack patterns.

### 3.4 Integrating Suricata's Output into Wazuh
Suricata writes its findings to a structured log file (`/var/log/suricata/eve.json`). This file was added to the Wazuh agent's configuration as a monitored log source:
```xml
<localfile>
  <log_format>json</log_format>
  <location>/var/log/suricata/eve.json</location>
</localfile>
```
This means Wazuh now ingests everything Suricata sees, in addition to everything it already monitored on the host itself, giving a single, unified view across both detection layers.

---

## 4. Validation: Did It Actually Work?

### 4.1 Confirming Suricata is capturing real traffic

"stats":{"capture":{"kernel_packets":1010,"kernel_drops":0}}

Suricata's own statistics confirmed it was actively reading live packets off the network interface, zero dropped packets, correctly bound to the right interface.

### 4.2 Confirming Wazuh is receiving Suricata's data
The Wazuh agent log confirmed active log collection:

wazuh-logcollector: INFO: Analyzing file: '/var/log/suricata/eve.json'.

And the dashboard confirmed the agent was actively forwarding events end-to-end (383 total events logged from `ubuntu-victim` in a 24-hour window during testing).

### 4.3 Re-running the original reconnaissance test
The exact scan from Report 2 was repeated, along with a more aggressive variant:

nmap -sV -T4 192.168.50.4
sudo nmap -sS -A -T5 -p- 192.168.50.4


### 4.4 Result: Zero alert-type events generated

sudo grep -c "event_type.:.alert" /var/log/suricata/eve.json
→ 0

Despite confirmed, successful packet capture, Suricata's default community ruleset did **not** flag either scan as an "alert."

---

## 5. Key Finding (The Important Part)

This is the single most valuable finding in this phase of the lab, **and it's a finding, not a failure.**

Suricata's default signature set ("Emerging Threats Open") is built primarily to catch **known malicious payloads and exploit patterns** (malware callbacks, specific CVE traffic, known bad IP/domain indicators). Generic **port-scan behavior detection is not enabled out of the box** — it typically requires a separate, dedicated rule category or explicit anomaly/threshold tuning that isn't part of a default install.

In other words: **deploying a tool correctly and having it actually detect threats are two different milestones**, and the gap between them is exactly where real SOC analysts spend much of their tuning work. A freshly installed IDS with default rules is not the same as a properly tuned one.

---

## 6. Incident Report

**Incident ID:** SOC-LAB-2026-003
**Date/Time:** December 15–16, 2026
**System under test:** ubuntu-victim (192.168.50.4)
**Tooling added:** Suricata 7.0.3 (NIDS), integrated with Wazuh via `eve.json` log forwarding

**Summary:** A network IDS (Suricata) was deployed to close a previously identified detection gap (undetected network reconnaissance). Suricata was confirmed to be successfully capturing live network traffic and forwarding structured logs into the existing Wazuh pipeline. However, repeated reconnaissance scans (including an aggressive full-port scan) produced zero alert-level detections under Suricata's default ruleset.

**Root cause:** The default "Emerging Threats Open" ruleset does not include generic port-scan detection signatures; these require either Suricata's built-in threshold/anomaly detection features to be explicitly enabled, or a dedicated scan-detection rule category to be added.

**MITRE ATT&CK relevance:**

| Technique | ID | Relevance |
|---|---|---|
| Network Service Discovery | T1046 | The reconnaissance activity itself (Nmap scanning) |
| Active Scanning | T1595 | Broader technique classification for the probing behavior |

**Severity:** Informational — infrastructure successfully deployed and validated end-to-end; detection coverage gap identified and documented with a clear remediation path.

**Recommended remediation:**
- Enable or add a dedicated port-scan detection rule category (e.g. Suricata's built-in `stream`/anomaly detection, or community scan-detection rulesets)
- Configure Suricata's threshold settings to flag rapid connection attempts across multiple ports from a single source
- Periodically validate detection coverage with known-technique test traffic (as done here), rather than assuming a default install provides full coverage

---

## 7. Key Takeaways

- **Infrastructure deployment success ≠ detection success.** Suricata was correctly installed, configured, and confirmed to be actively processing live traffic, but that alone didn't close the original gap.
- **Default rulesets have scope limits.** Community signature sets are weighted toward known-bad traffic patterns, not generic behavioral anomalies like scanning, these require deliberate tuning.
- **Validation testing matters.** Without re-running the original test case, this gap would have gone unnoticed, a lab (or a live environment) can *look* fully protected while still having real blind spots.
- This reinforces the core theme of this entire lab series: **detection is a continuous, layered, and iterative process**, not a one-time deployment.

---

## 8. Screenshots

- `screenshots/01-wazuh-dashboard-1hr-activity.png` — Wazuh dashboard confirming active log activity from `ubuntu-victim` in a recent 1-hour window
<img width="2872" height="1562" alt="01-wazuh-dashboard-1hr-activity" src="https://github.com/user-attachments/assets/bae1f0e2-be5f-44ed-ab6f-86f2ccffed55" />

- `screenshots/02-wazuh-dashboard-24hr-activity.png` — Wazuh dashboard showing 383 total events forwarded from the monitored endpoint over 24 hours, confirming the agent and pipeline were healthy throughout testing
<img width="2874" height="1564" alt="02-wazuh-dashboard-24hr-activity" src="https://github.com/user-attachments/assets/9fab32e7-1bad-4272-bf63-20aa7a4b36b7" />

- `screenshots/03-suricata-event-type-breakdown.png` — Breakdown of all event types Suricata logged (`dhcp`, `flow`, `ssh`, `stats`) with zero `alert`-type events present, the key evidence behind this report's central finding
<img width="1018" height="104" alt="03-suricata-event-type-breakdown" src="https://github.com/user-attachments/assets/d085b617-98d2-447a-b480-49a950aafcd8" />

---

## 9. Skills Demonstrated

- Network Intrusion Detection System (NIDS) deployment and configuration (Suricata)
- Multi-layer SIEM integration (forwarding a third-party tool's logs into an existing SIEM pipeline)
- Systematic troubleshooting of network interface and service configuration issues
- Critical evaluation of default security tool configurations (not assuming "installed" means "effective")
- Honest, evidence-based security documentation, including negative/null results

---

## 10. Next Steps

Planned future additions to this lab:
- Enable Suricata's scan-detection ruleset/threshold tuning and re-validate the same test case to confirm the gap is fully closed
- Test a simulated malicious file (EICAR test string) to validate Suricata's existing malware-signature detection, which is already active by default
- Build a basic automated response (e.g. auto-blocking a scanning source IP after a tuned detection rule fires)
