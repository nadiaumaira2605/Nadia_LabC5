# Nadia_L01B03
## IKB21403: Vulnerability Analysis — Lab_C5 Report

## Introduction
This report documents the enumeration and vulnerability analysis activities carried out in **Lab_C5** using a virtualized testing setup. Rather than guessing exposed services, each check was run directly against the target machine to observe how it responds and what information it leaks. All testing stayed strictly within an isolated local lab environment so no external networks were touched.

## Lab Environment
- **Attacker Machine:** Kali Linux (VirtualBox)
- **Target Machine:** Metasploitable 2 (`192.168.56.102`)
- **Network Setup:** VirtualBox Host-Only Network

## Summary of Completed Challenges

| No | Challenge | Title | Command Used | Key Finding | Simple Explanation |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Challenge 1 | NetBIOS Enumeration | ![Challenge 1 Part 1](Challenge1.png) ![Challenge 1 Part 2](Challenge1.1.png) | NetBIOS and SMB host details discovered across the continuous output | Checking NetBIOS shows how a machine announces its name and file-sharing roles on a local network, and keeping both parts together preserves the full output so no details get cut off. |
| 2 | Challenge 2 | Fast Nmap Scan | ![Challenge 2](Challenge2.png) | Common TCP ports identified as open on `192.168.56.102` | A quick scan of frequent ports gives a fast map of where the host is listening, saving time before running deeper checks on specific services. |
| 4 | Challenge 9 | FTP Banner | ![Challenge 9](Challenge9.png) | Service banner showed `220 (vsFTPd 2.3.4)` on port 21 | Connecting directly to port 21 lets the server state its software and version up front, which is a classic first clue when checking for known flaws. |
| 5 | Challenge 10 | Anonymous FTP Login | ![Challenge 10](Challenge10.png) | Anonymous login succeeded (`230`) and `ls` completed cleanly | Allowing `anonymous` access means anyone on the network can sign in without a personal account, so checking what is visible is an important access check. |
| 6 | Challenge 11 | SMB NSE Enumeration | ![Challenge 11](Challenge11.png) | Found `Unix (Samba 3.0.20-Debian)` and `metasploitable.localdomain` | Running SMB scripts on port 445 pulls system and domain details straight from the file-sharing service, confirming both the Samba version and host identity. |
| 7 | Challenge 13 | NFS Exports | ![Challenge 13](Challenge13.png) | Exported directory `/` listed with `*` access | Seeing `/` exported to `*` means the root filesystem is advertised as shareable to any host, which is a major misconfiguration risk if left unrestricted. |
| 8 | Challenge 16 | Version Detection | ![Challenge 16](Challenge16.png) | Identified versions across open ports (vsftpd, OpenSSH, Apache, Samba, MySQL, PostgreSQL) | Version detection goes past open-or-closed port status to show exact software builds, helping narrow down which services actually need patching or closer review. |
| 9 | Challenge 17 | OS Detection | ![Challenge 17](Challenge17.png) | Detected `Linux 2.6.9 - 2.6.33` (`Linux 2.6.X`, 1 hop) | Comparing TCP/IP stack responses lets Nmap estimate the underlying operating system family and kernel range without needing login credentials. |
| 10 | Challenge 18 | Finger Enumeration | ![Challenge 18](Challenge18.png) | `finger @192.168.56.102` returned `Connection refused` | A refused connection on the Finger port means that legacy user-lookup service isn't answering, reducing one older avenue for gathering account details. |
| 11 | Challenge 19 | RPC Info | ![Challenge 19](Challenge19.png) | Listed `portmapper`, `status`, `nfs`, `nlockmgr`, and `mountd` | Querying `rpcinfo` shows which remote procedure services are registered and on which ports, which ties closely to how file sharing like NFS operates. |
| 12 | Challenge 29 | SMTP Enumeration via Nmap | ![Challenge 29](Challenge29.png) | `smtp-enum-users` hit an unhandled `RCPT` status; no open relay found | Automated SMTP scripts test whether the mail server leaks usernames or relays mail for outsiders (here it wasn't acting as an open relay, and `RCPT` enumeration didn't return a user list.) |
```[cite: 5]

## Conclusion
Through Lab C5 on Metasploitable 2 (`192.168.56.102`), I learned how active port, service, OS, and protocol enumeration (across FTP, SMB, NFS, RPC, SMTP, NetBIOS, and Finger) exposes system details and misconfigurations and how to document those findings clearly with visual proof in `README.md`.
