# Task 9: Network Vulnerability Scanning

# Objective

The objective of this task is to gain hands-on experience in network reconnaissance and vulnerability scanning using Nmap. This task focuses on identifying open ports, running services, operating systems, and potential vulnerabilities within an authorized local network environment.

# Tools Used

- Nmap (Primary Tool)
- Kali Linux (Virtual Machine)

# Concepts Covered

- Network scanning and reconnaissance
- Port scanning
- Service enumeration
- OS detection
- Vulnerability identification
- Risk analysis and documentation

# Target Scope

All scans were performed on localhost and local network systems that are owned and authorized for testing.
No external or unauthorized systems were scanned.

# Scanning Methodology

1. Basic Port Scanning

- Identified open and closed ports on the target system.
nmap 127.0.0.1

2. Local Network Scanning

- Scanned the local network to discover live hosts and exposed ports.
nmap 192.168.1.0/24

3. Service Enumeration

- Detected services and their versions running on open ports.
nmap -sV 127.0.0.1

4. Operating System Detection

- Identified the operating system running on the target host.
sudo nmap -O 127.0.0.1

5. Vulnerability Scanning

- Used Nmap NSE scripts to identify known vulnerabilities and misconfigurations.
nmap --script vuln 127.0.0.1

6. Saving Scan Results

- Saved scan outputs for documentation and analysis.
nmap -sV -O 127.0.0.1 -oN scan_results.txt

# Risk Analysis

- Open ports increase the attack surface of a system
- Exposed services can be targeted if outdated or misconfigured
- OS fingerprinting helps attackers plan targeted attacks
- Regular scanning helps detect risks before exploitation

# Security Recommendations

- Close unused ports and services
- Keep services updated and patched
- Use firewalls to restrict access
- Monitor network traffic regularly
- Perform periodic vulnerability scans