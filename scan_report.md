# Local Network Port Scan Project

![Network Scan](Screenshots/02_quick_scan.png)

## Project Overview
This project demonstrates **network reconnaissance** on a local network using **Nmap** and optional **Wireshark** packet captures.  
The goal is to identify open ports, running services, and potential security risks to improve network security awareness.

## Objective
- Learn how to discover open ports on devices in a local network.
- Understand network service exposure and potential security risks.
- Gain practical experience with **network scanning tools**.

## Tools Used
- **Kali Linux VM** – primary environment for scanning.
- **Nmap** – for network and port scanning.
- **Wireshark** (optional) – for capturing and analyzing network packets.

## Workflow
1. **Identify Local IP and Subnet**  
   - Command: `ip -4 addr show && ip -4 route show`  
   - Screenshot: `Screenshots/01_local_ip.png`

2. **Quick Nmap Scan (Top 100 Ports)**  
   - Command: `nmap -sT --top-ports 100 -T3 192.168.1.0/24`  
   - Screenshot: `Screenshots/02_quick_scan.png`

3. **Deep Scan of Selected Host (Optional)**  
   - Command: `sudo nmap -sS -sV -O -p- 192.168.1.10`  
   - Screenshot: `Screenshots/03_deep_scan.png`

4. **Packet Capture (Optional)**  
   - Command: `sudo tshark -i eth0 -w scan_capture.pcap`  
   - Screenshot: `Screenshots/04_wireshark.png`

5. **Local Host Service Check**  
   - Command: `sudo ss -tulnp`  
   - Screenshot: `Screenshots/05_host_services.png`

6. **Analyze Results and Identify Risks**  
   - Open ports and services per host are documented in `scan_report.md`.

## Risk Summary
| Host IP        | Open Ports | Services | Risk Level | Recommendation |
|----------------|------------|---------|------------|----------------|
| 192.168.1.10   | 22;80      | SSH;HTTP| Medium     | Enable key auth, patch apps |
| 192.168.1.15   | 139;445    | SMB     | High       | Disable SMBv1, enforce auth |
| 192.168.1.20   | 3389       | RDP     | High       | Restrict via VPN/firewall |

*(Add more rows in `scan_report.md` as needed.)*

## Folder Structure
