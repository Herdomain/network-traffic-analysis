# 🌐 Network Security Analysis (Wireshark & Nmap)

Every open port is a potential entry point. Every packet tells a story.

This project uses Wireshark and Nmap to uncover what's exposed on a network, analyze how systems are communicating, and identify risks before an attacker does.

---

## What Was Analyzed

Working in a simulated environment, network scanning and traffic capture were combined to build a complete picture of the network's attack surface:

- **Nmap** — Scanned for open ports and active services, with priority on commonly exploited ports such as Telnet (23) and RDP (3389)
- **Wireshark** — Captured live traffic to analyze communication patterns, protocol behavior, and anomalies at the packet level
- **Correlation** — Open port findings were cross-referenced with captured traffic to connect what's exposed with what's actually being used

---

## Key Findings

- Identified open ports and active services across the simulated network
- Flagged high-risk services exposed on commonly exploited ports
- Analyzed packet-level traffic to understand system communication patterns and surface anomalies

---

## Artifacts & Outputs

- Nmap scan results with open port and service inventory
- Wireshark packet captures with annotated traffic analysis
- Risk assessment of exposed services

> 📌 *Wireshark and Nmap screenshots coming soon.*

---

## If Suspicious Traffic Were Identified

1. **Validate** — Confirm unusual traffic patterns; rule out expected services or misconfigured tools
2. **Investigate** — Identify source and destination IPs; analyze protocol behavior, frequency, and timing
3. **Escalate** — Flag potential malicious activity such as port scanning or unauthorized access attempts; document and notify the appropriate team
4. **Contain** — Recommend blocking suspicious IPs and disabling unnecessary open ports
5. **Improve** — Increase monitoring on high-risk ports; implement network-based alerting rules

---

## Framework Alignment

| Framework | Application |
|---|---|
| MITRE ATT&CK | Technique mapping — reconnaissance, initial access |
| NIST SP 800-61 | Detection and response workflow |
| CIS Controls | Open port risk assessment and network monitoring |
