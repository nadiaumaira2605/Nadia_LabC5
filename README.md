# Nadia_LabC5
# IKB21403: Vulnerability Analysis — Lab C5 Report

## Introduction
This report documents the enumeration and vulnerability analysis activities carried out in **Lab C5** using a virtualized testing setup. Rather than guessing exposed services, each check was run directly against the target machine to observe how it responds and what information it leaks. All testing stayed strictly within an isolated local lab environment so no external networks were touched.

## Lab Environment
- **Attacker Machine:** Kali Linux (VirtualBox)
- **Target Machine:** Metasploitable 2 (`192.168.56.102`)
- **Network Setup:** VirtualBox Host-Only Network
