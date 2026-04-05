# 🌐 Network Traffic Analysis (Wireshark & Nmap)

Every open port is a potential entry point. Every packet tells a story. 
This project uses Wireshark and Nmap to map active devices on a virtual 
network, identify exposed services, and surface potential vulnerabilities 
— simulating the reconnaissance and analysis phase of a real network 
security assessment.

---

## Environment

Analysis was conducted on a virtualized network environment using Kali 
Linux. Three devices were identified within the subnet **10.0.2.0/24**.

---

## Network Device Inventory

| Device IP | Hostname | MAC Address | OS | Open Ports |
|---|---|---|---|---|
| 10.0.2.2 | DESKTOP-HOPPJ86 | 52:55:0A:00:02:02 | Microsoft Windows | TCP 135 (RPC), TCP 445 (SMB), TCP 3389 (RDP), TCP 5357 |
| 10.0.2.3 | linux-server | 08:00:27:DC:6A:7C | Linux | TCP 53 (DNS) |
| 10.0.2.15 | Unknown | Unknown | Unknown | Potentially blocked by firewall |

> ⚠️ **Notable finding:** TCP 3389 (RDP) is open on 10.0.2.2 — a 
> commonly exploited port and a high-priority target in brute force 
> and credential-based attacks.

---

## Methodology

**Step 1 — Identify the Network**

The `ip a` command was run on the Kali machine to identify the local 
IP address and confirm the active network interface before scanning.

![ip a command output identifying network IP](images/ip-command.png)

**Step 2 — Run Nmap Scan**

An intense Nmap scan was executed with superuser privileges to enable 
OS detection, service version identification, and traceroute across 
the subnet.
```bash
sudo nmap -A 10.0.2.0/24
```

![Nmap intense scan running against the subnet](images/nmap-scan.png)

**Step 3 — Analyze Open Ports**

The scan confirmed open ports on 10.0.2.2 and 10.0.2.3. IP 10.0.2.2 
was identified as a Microsoft Windows machine running Remote Procedure 
Call (RPC) on TCP 135 and RDP on TCP 3389.

![Open ports discovered on 10.0.2.2 and 10.0.2.3](images/open-ports.png)

**Step 4 — Capture and Filter Traffic in Wireshark**

Wireshark captured live network traffic during the scan. An HTTP filter 
was applied to reduce noise and focus on application-layer traffic. 
HTTP packet analysis confirmed a Microsoft Windows server on the network.

![HTTP filter in Wireshark confirming Microsoft server](images/http-filter.png)

**Step 5 — Identify Connectivity Issues**

Analysis of the packet capture revealed incomplete three-way handshakes 
on several connections — indicating potential network congestion, device 
misconfiguration, or active firewall blocking. This resulted in missing 
packet data for 10.0.2.15, which could not be fully identified.

![Network unreachable error observed in Wireshark](images/network-unreachable.png)

---

## Key Findings

**High-Risk Exposure — RDP Open on 10.0.2.2**
TCP 3389 is open and accessible. RDP is one of the most frequently 
targeted services in brute force and credential stuffing attacks. 
Without MFA or IP restrictions, this represents a significant 
attack surface.

**SMB Exposed — TCP 445 on 10.0.2.2**
SMB (Server Message Block) on TCP 445 is associated with several 
critical vulnerabilities including EternalBlue. Exposure of this 
port without patching and access controls increases lateral movement 
risk significantly.

**Incomplete Packet Capture**
The three-way handshake was not fully established on several 
connections, resulting in incomplete traffic data. This limits 
visibility into 10.0.2.15 and suggests firewall rules or 
connectivity issues requiring further investigation.

---

## If Suspicious Traffic Were Identified

1. **Validate** — Confirm unusual traffic patterns against expected 
   baseline behavior; rule out legitimate services
2. **Investigate** — Identify source and destination IPs; analyze 
   protocol behavior, port usage, and packet frequency
3. **Escalate** — Flag potential malicious activity such as port 
   scanning or unauthorized RDP attempts; document and notify 
   the appropriate team
4. **Contain** — Recommend blocking suspicious IPs and restricting 
   unnecessary open ports
5. **Improve** — Implement network-based alerting on high-risk ports; 
   increase monitoring on RDP and SMB traffic

---

## Recommendations

**Immediate**
- Restrict RDP (TCP 3389) access to authorized IPs only via firewall rules
- Disable SMB (TCP 445) if not required; apply patches if in use
- Investigate 10.0.2.15 to determine whether the firewall block 
  is intentional or a misconfiguration

**Long-Term**
- Enforce MFA on all RDP-accessible systems
- Implement network segmentation to isolate high-risk services
- Deploy IDS/IPS to monitor and alert on suspicious port activity
- Conduct regular Nmap scans to track changes in the network 
  attack surface over time

---

## Framework Alignment

| Framework | Application |
|---|---|
| MITRE ATT&CK | Reconnaissance (T1046), Initial Access via RDP (T1133) |
| NIST SP 800-61 | Detection and response workflow |
| CIS Controls v8 | Network monitoring, open port risk assessment |

---

## Artifacts & Outputs

- Nmap scan results with device inventory
- Wireshark packet capture with annotated traffic analysis
- Network device table with IP, MAC, OS, and open port mapping
- Risk assessment of exposed services

> 📌 *Nmap scan output and Wireshark PCAP file coming soon.*
