# Nmap

Nmap (Network Mapper) is a network scanning tool used to discover hosts, identify open ports, detect services, and gather information about operating systems.

## 1. Host Discovery

| Option | Description |
|---|---|
| `-sn` | Discovers live hosts without performing a port scan. |
| `-sL` | Lists the targets without scanning them. |

## 2. Scan Types

| Option | Description |
|---|---|
| `-sT` | TCP Connect Scan. Completes the TCP three-way handshake with the target port. |
| `-sS` | SYN Scan. Sends a SYN packet and examines the response without completing the TCP handshake. |
| `-sU` | UDP Scan. Scans for open UDP ports and services. |

**TCP Connect Scan vs SYN Scan**

- `-sT`: Completes the three-way handshake.
- `-sS`: Performs only the initial SYN-based probing and does not complete the handshake when a port is open.
- SYN scans generally generate less connection activity, but they are not guaranteed to be stealthy.

## 3. Port Scanning

| Option | Description |
|---|---|
| `-F` | Fast mode. Scans the 100 most common ports. |
| `-p RANGE` | Specifies a range of ports to scan. |
| `-p-` | Scans all 65,535 TCP ports. |

Examples:

```bash
# Scan a specific port
nmap -p 80 192.168.1.1

# Scan a range of ports
nmap -p 10-1024 192.168.1.1

# Scan all TCP ports
nmap -p- 192.168.1.1

# Fast scan (100 most common ports)
nmap -F 192.168.1.1
```

**Note:** Ports 1–1023 are traditionally known as well-known ports.

## 4. OS and Service Detection

| Option | Description |
|---|---|
| `-O` | Attempts to identify the target's operating system. |
| `-sV` | Detects service versions running on open ports. |
| `-A` | Enables OS detection, version detection, script scanning, and traceroute. |
| `-Pn` | Skips host discovery and treats the target as online. Useful when a host does not respond to discovery probes. |

## 5. Timing Templates

`-T` controls the timing and speed of a scan.

| Option | Timing | Description |
|---|---|---|
| `-T0` | Paranoid | Very slow |
| `-T1` | Sneaky | Very slow |
| `-T2` | Polite | Slower, reduces network load |
| `-T3` | Normal | Default timing |
| `-T4` | Aggressive | Faster scanning |
| `-T5` | Insane | Very fast, potentially less reliable |

Example:

```bash
nmap -T4 192.168.1.1
```

## 6. Output Options

| Option | Description |
|---|---|
| `-v` | Verbose output. Displays more scanning information and progress. |
| `-oN FILENAME` | Saves output in normal text format. |
| `-oX FILENAME` | Saves output in XML format. |
| `-oG FILENAME` | Saves output in grepable format. |
| `-oA FILENAME` | Saves output in all three major formats: normal, XML, and grepable. |

Examples:

```bash
# Normal output
nmap -oN scan.txt 192.168.1.1

# XML output
nmap -oX scan.xml 192.168.1.1

# Grepable output
nmap -oG scan.gnmap 192.168.1.1

# Save in all major formats
nmap -oA scan 192.168.1.1
```

## 7. Practical Examples

```bash
# Discover live hosts on a local network
nmap -sn 192.168.1.0/24

# TCP Connect Scan
nmap -sT 192.168.1.1

# SYN Scan
sudo nmap -sS 192.168.1.1

# UDP Scan
sudo nmap -sU 192.168.1.1

# Detect service versions
nmap -sV 192.168.1.1

# Detect operating system
sudo nmap -O 192.168.1.1

# Aggressive scan
sudo nmap -A 192.168.1.1

# Skip host discovery
nmap -Pn 192.168.1.1

# Verbose scan
nmap -v 192.168.1.1
```

**Security note:** Only scan systems and networks you own or have explicit permission to test.


![nmap terminal example](nmapic.jpg)