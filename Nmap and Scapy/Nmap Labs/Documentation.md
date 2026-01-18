# Nmap Network Enumeration Lab

## Objective
To identify live hosts, open ports, running services, operating system details, and insecure configurations on a target network using Nmap.

---

## Commands Executed & Explanation

### 1. Host Discovery
```bash
nmap -sn 10.6.6.0/24

Explanation:
Discovers active hosts on the network without performing port scans.

2. Basic Port Scanning
bash
Copy code
nmap 10.6.6.23

Explanation:
Identifies open TCP ports on the target host.

3. Operating System Detection
bash
Copy code
sudo nmap -O 10.6.6.23

Explanation:
Attempts to identify the operating system running on the target.

4. Service & Version Detection
bash
Copy code
nmap -sV -A -T4 -p21 10.6.6.23

Explanation:
Detects service versions and performs aggressive scanning on the FTP service.

5. SMB Enumeration
bash
Copy code
nmap -A -p139,445 10.6.6.23
nmap --script smb-enum-shares.nse -p445 10.6.6.23

Explanation:
Enumerates SMB services and shared resources on the target system.

Summary of Findings
The scans revealed multiple exposed services, including FTP and SMB, with insecure configurations such as anonymous access and disabled security features.

Screenshots

Relevant screenshots for each scan are provided in the Screenshots/ folder below.