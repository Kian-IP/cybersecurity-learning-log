# Wireshark

## Overview

**Wireshark** is an open-source network protocol analyzer used to capture and inspect network traffic.

It allows users to examine packets exchanged between devices and understand how network communication works.

Wireshark is commonly used for:
- Network troubleshooting.
- Protocol analysis.
- Investigating suspicious network activity.
- Understanding communication between devices.
- Analyzing network traffic captured in PCAP files.

## 1. Tool Overview

Wireshark provides an interface for capturing and analyzing network traffic.

### Main Features

- **Live Capture:** Captures network packets directly from a selected network interface.
- **PCAP Analysis:** Opens previously captured network traffic for investigation.
- **Protocol Analysis:** Identifies and displays the protocols used in network communication.
- **Packet Inspection:** Allows users to examine individual packets and their contents.
- **Filtering:** Helps isolate specific packets from large amounts of network traffic.

### Network Interfaces

A network interface is a connection through which a device communicates with a network.

Examples include:
- Ethernet
- Wi-Fi
- Loopback

When starting a live capture, a network interface must be selected.

## 2. Packet Dissection

Packet dissection is the process of breaking down a captured packet into its individual components to understand its structure and contents.

Wireshark automatically analyzes packets and presents information in a readable format.

### Main Packet Details Sections

Wireshark provides three main sections when inspecting packets:

**1. Packet List**
- Displays captured packets in a table.
- Shows information such as packet number, time, source, destination, protocol, length, and information.

**2. Packet Details**
- Displays the internal structure of the selected packet.
- Organizes information into protocol layers.
- Allows individual protocol fields to be expanded and inspected.

**3. Packet Bytes**
- Displays the raw packet data in hexadecimal and ASCII formats.
- Shows the actual bytes contained in the packet.

### Protocol Layers

A packet can contain multiple layers of protocol information.

For example, a typical TCP communication packet may contain:
- Ethernet: Data link layer information.
- IP: Network layer information.
- TCP: Transport layer information.
- Application data: Information carried by the packet.

Examining these layers helps understand how data travels across a network.

## 3. Packet Navigation

Packet navigation involves moving through captured network traffic and inspecting individual packets.

### Packet List

The packet list provides an overview of all captured packets.

Important columns include:

| Column | Description |
|---|---|
| No. | Packet number |
| Time | Time the packet was captured |
| Source | Originating address |
| Destination | Receiving address |
| Protocol | Protocol identified by Wireshark |
| Length | Packet size in bytes |
| Info | Additional packet information |

### Inspecting Packets

Selecting a packet displays its detailed information in the Packet Details and Packet Bytes sections.

This makes it possible to investigate:
- Source and destination addresses.
- Protocol information.
- Packet headers.
- Data carried by the packet.

### Following Network Conversations

Following a conversation helps examine related packets exchanged between communicating devices.

It can be useful when investigating a specific connection instead of examining packets individually.

## 4. Packet Filtering

Packet filtering allows users to narrow down captured traffic and focus on packets relevant to an investigation.

Wireshark provides display filters that control which packets are shown without deleting the original captured traffic.

### Display Filters

Some basic display filter examples:

| Filter | Purpose |
|---|---|
| `dns` | Displays DNS traffic |
| `http` | Displays HTTP traffic |
| `tcp` | Displays TCP packets |
| `udp` | Displays UDP packets |
| `icmp` | Displays ICMP packets |
| `ip.addr == 192.168.1.1` | Displays packets involving a specific IP address |

### Why Filtering Matters

Network captures can contain thousands or even millions of packets.

Filters help analysts:
- Focus on specific protocols.
- Investigate communication involving particular IP addresses.
- Reduce unnecessary information.
- Identify relevant traffic more efficiently.

**Important:** Display filters do not remove packets from the original capture. They only control which packets are displayed.

## 5. Practical Applications

Wireshark can be used in several cybersecurity and networking scenarios:

- Investigating unexpected network connections.
- Troubleshooting communication problems.
- Examining DNS requests and responses.
- Understanding TCP and UDP communication.
- Inspecting traffic between devices.
- Investigating potentially suspicious network activity.

## 6. Key Takeaways

After completing the TryHackMe Wireshark: The Basics room, I covered the following concepts:

- Understanding the purpose of Wireshark.
- Capturing and analyzing network traffic.
- Understanding packet dissection.
- Navigating captured packets.
- Identifying important packet information.
- Using display filters to investigate specific traffic.

Wireshark provides visibility into network communication and is an important tool for learning network security and packet analysis.

## Further Learning

Topics to explore next:

- TCP three-way handshake analysis.
- DNS request and response analysis.
- HTTP and HTTPS traffic inspection.
- Identifying suspicious network connections.
- Analyzing PCAP files from practical security scenarios.

---

**Related Learning:**
- [TryHackMe - Wireshark: The Basics](../tryhackme/wireshark-the-basics.md)

*These notes cover introductory Wireshark concepts. They will be expanded as I gain more experience with practical packet analysis.*