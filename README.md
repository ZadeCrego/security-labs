# Security labs

Summaries of hands-on cybersecurity labs completed at Marian University. All work was performed in authorized, isolated lab environments.

## Vulnerability assessment
**Tools and focus:** Nmap, Nessus
- Scanned authorized lab networks to identify hosts, open ports, running services, and potential attack surface.
- Analyzed Nessus findings and prioritized remediation by potential impact.

## Security monitoring and log analysis
**Tools and focus:** Splunk, Wireshark
- Searched and correlated security logs in Splunk to investigate suspicious activity and indicators of compromise.
- Analyzed packet captures in Wireshark, including identifying FTP credentials sent in cleartext.

## Intrusion detection and alert tuning
**Tools and focus:** Snort, pfSense
- Evaluated Snort running in passive mode, which detected attacks on a web server without blocking them, and recommended inline prevention and network segmentation.
- Investigated HTTP inspection alerts, identified false positives, and documented the reasoning for suppressing them.

## Network defense and secure remote access
**Tools and focus:** pfSense, VPN
- Configured firewall and access control rules to segment a network and restrict unauthorized access.
- Configured and tested VPN connections, evaluating their encryption and authentication.

## System hardening
**Tools and focus:** Windows, Linux
- Applied hardening techniques to reduce attack surface and improve endpoint security.

## AWS command line fundamentals
**Tools and focus:** AWS CLI (Cybr: Getting Started with the AWS CLI)
- Configured an AWS CLI profile and authenticated with access keys.
- Ran IAM commands to retrieve user and policy details.

## AWS IAM enumeration and access review
**Tools and focus:** AWS IAM, AWS CLI (Cybr: Introduction to AWS IAM Enumeration)
- Enumerated IAM users, groups, roles, and managed and inline policies to determine effective permissions.
- Documented the risks of permission creep, stale accounts, and privilege escalation when access isn't reviewed regularly.

## Social engineering simulation
**Tools and focus:** Social-Engineer Toolkit, OSINT
- Performed reconnaissance and ran an authorized spear phishing simulation in an isolated lab to test security awareness.
- Analyzed SPF, DKIM, and DMARC email controls and recommended countermeasures.

## Web exploitation and post-exploitation
**Tools and focus:** Metasploit, Meterpreter
- Exploited a stored cross-site scripting (XSS) vulnerability in an isolated lab to gain an initial foothold.
- Enumerated hosts and demonstrated lateral movement toward an internal target.

## Password and wireless security
**Tools and focus:** John the Ripper, CeWL, Aircrack-ng
- Built custom wordlists and applied rule-based variations to test password strength.
- Cracked a WPA2 passphrase from a captured handshake in an isolated lab, showing the risk of weak wireless passwords.

## Browser fingerprinting and privacy
**Tools and focus:** Firefox, Chrome, Android
- Compared browser fingerprints across versions and devices to see which attributes can identify a user, even when cookies are blocked.
