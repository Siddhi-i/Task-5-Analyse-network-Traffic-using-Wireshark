# Task 5 — Capture and Analyze Network Traffic Using Wireshark

## Overview
This project involves capturing and analyzing live network traffic using Wireshark. The goal is to observe network communication, identify various protocols, and understand how data flows across a network.

---

## Objectives
- Install and configure Wireshark.
- Capture network packets from an active network interface.
- Apply display filters to view specific protocols.
- Identify and document observed protocols.
- Summarize findings and packet behavior.

---

## Steps Performed

### 1. Installation
Wireshark was installed from the official website: https://www.wireshark.org/download.html.
Npcap was installed as part of the setup to enable packet capture on Windows.

### 2. Starting the Capture
Wireshark was launched, and the active network interface (Wi-Fi) was selected. Packet capture was started by clicking the **blue shark fin** icon.

### 3. Generating Network Traffic
To generate network activity, websites were visited and a ping command was executed using:
```bash
ping google.com
```

### 4. Stopping the Capture
After one minute, the capture was stopped using the **red square** button. The captured packets appeared in the main interface.

### 5. Applying Filters
To analyze specific traffic, display filters were applied:
- `dns` — for domain name resolution packets
- `tcp` — for connection-based communication
- `icmp` — for ping traffic
- `tls` — for encrypted HTTPS traffic

### 6. Identifying Protocols
The **Protocol** column displayed multiple protocols such as:
- ARP
- DNS
- TCP
- TLS (HTTPS)
- ICMP

These protocols work together to establish, manage, and secure communication across the network.

### 7. Exporting the Capture
The capture was exported as a `.pcapng` file through **File → Save As**, named `Task5_Network_Capture.pcapng`.

### 8. Findings and Analysis
The capture showed that most network activity used encrypted HTTPS (TLS) instead of plain HTTP. Different protocols worked together to complete the communication process. ARP and DNS resolved local and domain addresses, TCP managed reliable data transfer, and TLS ensured secure communication. No suspicious or abnormal traffic was detected during the capture.

---

## Summary Table

| Protocol | Function | Description |
|-----------|-----------|--------------|
| ARP | Address Resolution | Maps IP addresses to MAC addresses in local network |
| DNS | Name Resolution | Resolves domain names to IP addresses |
| TCP | Connection Management | Ensures reliable transmission of packets |
| TLS (HTTPS) | Encryption | Provides secure web communication |
| ICMP | Connectivity | Used for ping and network testing |

---

## Observations
- DNS queries were sent before establishing HTTPS sessions.
- TCP connections were established on port 443 for secure web traffic.
- TLS handshake packets confirmed encrypted communication.
- ICMP packets were observed during ping testing.
- ARP packets showed normal local network mapping behavior.

---

## Conclusion
This experiment demonstrated how Wireshark can be used to capture and analyze network traffic. Multiple layers of communication were observed, each serving a specific function. The analysis provided insight into how encryption and protocol interaction ensure secure and efficient data exchange.

---

## Author
Siddhi I  
Internship Task 5 — Network Traffic Analysis using Wireshark
