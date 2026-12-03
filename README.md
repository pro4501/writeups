# Security Write-ups

Offensive security write-ups and VAPT reports by **Pratham Brahmbhatt**: boot-to-root machines and web ranges,
all attacked in isolated labs or on platforms that authorise it. Each write-up covers the full kill chain
(recon, enumeration, initial access, privilege escalation), the issues I hit, and what I learned.

**Author:** Pratham Brahmbhatt, Penetration Tester · MSc Cybersecurity and Emerging Threats (Middlesex University London)

## Write-ups

| Target | Platform | Type | Key techniques | Write-up |
| --- | --- | --- | --- | --- |
| NovaTrack | Self-built lab | Web range (4/4 flags) | IDOR → UNION SQLi → MD5 crack → SSTI RCE → root via Python path hijack | [novatrack](novatrack/README.md) |
| HookLink | WebVerse Labs Pro | Web range (7/7 flags) | IDOR → account takeover → mass-assignment privesc → command injection → root RCE | [webverse-hooklink](webverse-hooklink/README.md) |
| PwnLab: Init | VulnHub | Boot-to-root, full VAPT report | 7 findings (3 Critical): LFI → polyglot upload → RCE via `lang` cookie → credential reuse → SUID PATH hijack + command injection → root | [pwnlab-init](pwnlab-init/README.md) |
| Tr0ll 1 | VulnHub | Boot-to-root | Anonymous FTP, pcap analysis, Hydra, overlayfs kernel exploit (CVE-2015-1328), writable root cron | [tr0ll-1](tr0ll-1/README.md) |
| Kioptrix Level 1.3 (#4) | VulnHub | Boot-to-root | SQL injection, lshell escape, MySQL `sys_exec` UDF as root | [kioptrix-4](kioptrix-4/README.md) |

## Repository layout

```
novatrack/           NovaTrack web range walkthrough (self-built lab)
webverse-hooklink/   HookLink web range write-up
pwnlab-init/         PwnLab: Init VAPT report (+ screenshots/, payloads/)
tr0ll-1/             Tr0ll 1 walkthrough
kioptrix-4/          Kioptrix 4 walkthrough
```

## Lab setup (VulnHub machines)

- **Hypervisor:** Oracle VirtualBox
- **Network:** a shared NAT Network (`192.168.2.0/24`), isolated from other networks
- **Attacker:** Kali Linux 2026.2

## Disclaimer

Everything here was done on intentionally vulnerable machines in my own lab, or on training platforms that authorise it.
The techniques are for education and authorised testing only. Flags are not published.
