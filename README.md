# security_plus_labs

Hands-on labs I'm building while studying for CompTIA Security+ (SY0-701) with Professor Messer's course. Each week has its own folder with a write-up and screenshots.

**Anthony Ireland** · Cybersecurity student at Miami Dade College
Target exam date: March 2027

## Lab Environment
* Host: Windows laptop running Oracle VirtualBox
* Isolated internal network "seclab" (10.10.10.0/24), no internet unless a VM needs updates
* Kali Linux (10.10.10.102): attacker / testing box
* Ubuntu Desktop (10.10.10.100): web server, nginx, Docker
* Windows Server 2025 (10.10.10.101): Windows and Active Directory labs
* Snapshots before every risky lab so I can roll back

## Progress
* [Week 0: Home Lab Build](week-00/)  VirtualBox, 3 VMs, isolated network, ping test
* [Week 1: Security Fundamentals](week-01/)  Control types grid, change request, nginx install
* [Week 2: Cryptography & PKI](week-02/)  Hash verification, my own CA serving HTTPS, steghide
* [Week 3: Threat Actors & Vulnerabilities](week-03/)  DVWA SQLi and XSS, email header analysis
* Week 4: Attacks & Mitigations (coming up)

## Tools Used So Far
Kali Linux, Ubuntu, Windows Server, VirtualBox, OpenSSL, nginx, Docker, DVWA, steghide, PowerShell, curl, scp, Gmail header analysis, TryHackMe

## Skills
* Building and isolating a virtual lab network
* PKI: creating a root CA, signing certificates with SANs, chain of trust
* Web attacks (SQL injection, XSS) and their fixes
* Email authentication (SPF, DKIM, DMARC) and header tracing
* Change management and documentation
