# VulnHub Write-ups

Walkthroughs of VulnHub boot2root machines, done in my own isolated home lab
(VirtualBox NAT Network, Kali Linux attacker). Each write-up covers recon, enumeration,
initial access, privilege escalation, the issues I hit and what I learned.

**Author:** Pratham Brahmbhatt, MSc Cybersecurity and Emerging Threats (Middlesex University London)

## Labs

| Machine | Difficulty | Key techniques | Write-up |
| --- | --- | --- | --- |
| Tr0ll 1 | Beginner | Anonymous FTP, pcap analysis, Hydra, overlayfs kernel exploit (CVE-2015-1328), writable root cron | [tr0ll-1](tr0ll-1/README.md) |
| Kioptrix Level 1.3 (#4) | Beginner | SQL injection, lshell escape, MySQL `sys_exec` UDF as root | [kioptrix-4](kioptrix-4/README.md) |

## Lab setup

- **Hypervisor:** Oracle VirtualBox
- **Network:** a shared NAT Network (`192.168.2.0/24`), isolated from other networks
- **Attacker:** Kali Linux 2026.2

## Disclaimer

These machines are intentionally vulnerable and were attacked only in my own lab.
The techniques here are for education and authorised testing only. Flags are not published.
