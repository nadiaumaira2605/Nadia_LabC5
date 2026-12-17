# Nadia_LabC5
# IKB21403: Vulnerability Analysis — Lab Report

## 1. Lab Environment
- **Attacker Machine:** Kali Linux (VirtualBox)
- **Target Machine:** Metasploitable 2 (`192.168.56.102`)
- **Network Setup:** VirtualBox Host-Only Network

## 2. Summary of Completed Challenges
| Challenge | Title | Command Used | Key Findings |
| :--- | :--- | :--- | :--- |
| 1 | NetBIOS Enumeration | `nbtscan` | Enumerated NetBIOS/SMB host details |
| 2 | Fast Nmap Scan | `nmap -F 192.168.56.102` | Identified open TCP ports rapidly |
| 7 | SMTP VRFY / EXPN | `nc 192.168.56.102 25` | Postfix returned `252 2.0.0 root` (`VRFY`) and `502` (`EXPN`) |
| 9 | FTP Banner | `nc 192.168.56.102 21` | Banner `220 (vsFTPd 2.3.4)` |
| 10 | Anonymous FTP Login | `ftp 192.168.56.102` | Anonymous login succeeded (`230`), directory checked |
| 11 | SMB NSE Enumeration | `nmap --script smb-os-discovery -p445 192.168.56.102` | Detected `Unix (Samba 3.0.20-Debian)`, `metasploitable`, `localdomain` |
| 13 | NFS Exports | `showmount -e 192.168.56.102` | `/` exported to `*` |
| 16 | Version Detection | `nmap -sV 192.168.56.102` | Identified service versions across open ports |
| 17 | OS Detection | `sudo nmap -O 192.168.56.102` | Detected `Linux 2.6.9 - 2.6.33` (`Linux 2.6.X`, 1 hop) |
| 19 | RPC Info | `rpcinfo -p 192.168.56.102` | Listed `portmapper`, `status`, `nfs`, `nlockmgr`, `mountd` |

## 3. Extra Challenges Completed
- **Challenge 18 (Finger):** `finger @192.168.56.102` returned `Connection refused` (service disabled/unreachable).
- **Challenge 29 (SMTP NSE):** `smtp-enum-users` returned an unhandled status code on `RCPT`; `smtp-open-relay` reported no open relay.

## 4. Evidence / Screenshots
- Add uploaded screenshot images here using `![Challenge 16](screenshot-c16.png)` after uploading them to the repository.
