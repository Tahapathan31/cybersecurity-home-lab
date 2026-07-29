# Cybersecurity Home Lab — Network Scanning & Packet Analysis

A self-built virtual lab used to practice core SOC/blue-team skills: network configuration, reconnaissance scanning, packet-level traffic analysis, and basic hardening concepts.

## Lab environment

| Component | Details |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Attacker machine | Kali Linux — `192.168.56.11` |
| Target machine | Windows 10 — `192.168.56.10` |
| Network mode | VirtualBox Internal Network (isolated from host/internet) |

Both VMs were placed on an isolated internal network so all scanning and traffic capture happens in a fully contained environment, with no risk to any real network.

## 1. Network setup

- Configured both VMs on the same VirtualBox Internal Network.
- Assigned static IPs manually (no DHCP on an internal network by default):
  - Windows: `192.168.56.10`
  - Kali: `192.168.56.11/24` via `sudo ip addr add 192.168.56.11/24 dev eth0`
- Verified connectivity with `ping`, after enabling the ICMP inbound rule in Windows Defender Firewall (blocked by default):
  ```
  51 packets transmitted, 51 received, 0% packet loss
  ```

## 2. Network scan (Nmap)

Ran a service/version detection scan against the Windows target:

```
nmap -sV -sC 192.168.56.10
```

**Initial result** — all 1000 ports showed as filtered, since Windows Firewall blocks inbound connections by default:

```
All 1000 scanned ports on 192.168.56.10 are in ignored states.
Not shown: 1000 filtered tcp ports (no-response)
```

**After enabling File & Printer Sharing and Remote Desktop** on the target, the scan revealed real open services:

```
PORT     STATE SERVICE       VERSION
135/tcp  open  msrpc         Microsoft Windows RPC
139/tcp  open  netbios-ssn   Microsoft Windows netbios-ssn
445/tcp  open  microsoft-ds?
3389/tcp open  ms-wbt-server Microsoft Terminal Services

Host script results:
| smb2-security-mode:
|   3:1:1:
|_    Message signing enabled but not required
```

Nmap also fingerprinted the target's hostname (`DESKTOP-DM4DBSI`) and OS build via the RDP certificate — a reminder of how much reconnaissance information a simple scan can reveal.

![Nmap scan results](screenshots/open%20ports.png)

## 3. Packet capture (Wireshark)

Captured live traffic on the Kali `eth0` interface while re-running the same Nmap scan, then filtered to isolate the relevant traffic:

```
ip.addr == 192.168.56.10
```

This surfaced the TCP three-way handshake pattern Nmap generates per port:
- **SYN** — Kali probes a port
- **SYN, ACK** — Windows responds that the port is open
- **RST** — Nmap tears down the connection immediately instead of completing the handshake (a "half-open" / SYN scan), allowing many ports to be checked quickly

![Wireshark SYN scan](screenshots/wireshark-syn-scan.png)
   ![Wireshark TCP detail](screenshots/tcp-detail.png)

## 4. Security analysis

| Finding | Risk | Mitigation |
|---|---|---|
| RDP (3389) open | One of the most commonly targeted ports for brute-force and initial-access attacks in real-world incidents | Never expose RDP directly; restrict access behind a VPN or allow-listed IPs |
| SMB (445) — signing enabled but not required | Vulnerable to SMB relay attacks | Enforce SMB signing as *required* via Group Policy (`Microsoft network server: Digitally sign communications (always)`) |
| No inbound filtering by default | N/A (this is actually the firewall working correctly pre-configuration) | Confirms the value of default-deny firewall posture — services should be opened deliberately, not left open |

## 5. Detection concept

The scan itself produces a recognizable signature: many SYN packets sent to many different destination ports from a single source IP in a short time window. In a monitored environment, this is exactly the kind of pattern:
- An IDS/IPS (e.g. Snort, Suricata) would flag via a port-scan rule
- A SIEM correlation rule would catch by counting distinct destination ports per source IP within a time window (e.g. 20+ ports in 60 seconds)

## Skills demonstrated

- VM networking configuration (static IP assignment, isolated network segmentation)
- Firewall behavior and troubleshooting (ICMP/ping rules, default-deny posture)
- Reconnaissance scanning with Nmap (service/version detection, script scanning)
- Packet-level traffic analysis with Wireshark (TCP handshake, filtering)
- Basic vulnerability identification and hardening recommendations

## Next steps

- Generate and analyze a failed-logon event (Event ID 4625) via an RDP connection attempt with incorrect credentials, reviewed in Windows Event Viewer
- Set up Splunk Free or the ELK stack to ingest logs and write a basic detection query for repeated failed logons / port-scan activity
