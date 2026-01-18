# Scapy Packet Analysis Lab

## Objective
To analyze, capture, and craft network packets in order to understand how devices communicate at the packet level.

---

## Commands Executed & Explanation

### 1. Launching Scapy
```bash
sudo scapy

Explanation:
Starts the Scapy interactive shell with administrative privileges.

2. Viewing Protocol Structures
python
Copy code
ls()
ls(IP)

Explanation:
Displays available protocols and the structure of the IP header fields.

3. Packet Sniffing (ICMP Traffic)
python
Copy code
paro = sniff(iface="br-internal", filter="icmp", count=10)

Explanation:
Captures ICMP packets on the internal network interface.

4. Packet Inspection
python
Copy code
paro.summary()
paro.nsummary()
paro[1]

Explanation:
Displays a summary of captured packets and inspects individual packet details.

5. Packet Crafting & Sending
python
Copy code
send(IP(dst="10.6.6.23")/ICMP()/"test")
send(IP(dst="10.6.6.23")/TCP(dport=445, flags="S"))

Explanation:
Creates and sends custom ICMP and TCP packets to a target host.

Summary of Findings
The lab demonstrated successful packet capture, inspection, and crafting, highlighting how packet-level analysis is used in cybersecurity.

Screenshots
Screenshots of packet captures and outputs are available in the Screenshots/ folder below.
