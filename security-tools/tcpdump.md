# tcpdump

`tcpdump` is a command-line packet analyzer used to capture and inspect network traffic.

## 1. Capturing Packets

| Option | Description |
|---|---|
| `-i INTERFACE` | Specifies which network interface to capture packets from. |
| `-i any` | Captures packets from all available interfaces. |
| `-i eth0` | Captures packets from the `eth0` interface. |
| `-w FILENAME` | Saves captured packets to a file. |
| `-r FILENAME` | Reads packets from a previously saved capture file. |
| `-c COUNT` | Specifies the number of packets to capture. |
| `-n` | Disables hostname resolution. |
| `-nn` | Disables both hostname and port-name resolution. |
| `-v` | Displays more detailed packet information. |

## 2. Filtering Packets

### Host Filtering

| Filter | Description |
|---|---|
| `host HOSTNAME` | Captures packets involving a specific host. |
| `src host HOSTNAME` | Captures packets originating from a specific host. |
| `dst host HOSTNAME` | Captures packets destined for a specific host. |

### Port Filtering

| Filter | Description |
|---|---|
| `port NUMBER` | Captures packets involving a specific port. |

### Packet Length Filtering

| Filter | Description |
|---|---|
| `greater LENGTH` | Captures packets greater than the specified length. |
| `less LENGTH` | Captures packets smaller than the specified length. |

### Logical Operators

You can combine filters using logical operators:

- `and` - Both conditions must be true.
- `or` - At least one condition must be true.
- `not` - Excludes packets matching a condition.

## 3. Displaying Packets

| Option | Description |
|---|---|
| `-q` | Produces quick output with brief information. |
| `-e` | Displays the link-layer header. |
| `-A` | Displays packet data in ASCII format. |
| `-XX` | Displays packet data in hexadecimal and ASCII, including the link-layer header. |

## 4. Examples

```bash(type sudo at the beginning each time or simply enter root mode by sudo su)
# Capture packets on a specific interface
sudo tcpdump -i eth0

# Capture packets on all interfaces
sudo tcpdump -i any

# Capture only 10 packets
sudo tcpdump -c 10

# Save captured packets to a file
sudo tcpdump -i eth0 -w capture.pcap

# Read packets from a saved file
tcpdump -r capture.pcap

# Capture traffic involving a specific host
sudo tcpdump host 192.168.1.10

# Capture traffic from a specific source
sudo tcpdump src host 192.168.1.10

# Capture traffic involving port 80
sudo tcpdump port 80

# Display packet data in ASCII
sudo tcpdump -A

# Display packet data in hexadecimal and ASCII
sudo tcpdump -XX

# Disable hostname and port resolution
sudo tcpdump -nn
```
## Example

![tcpdump terminal example](tcpdumppic.jpg)