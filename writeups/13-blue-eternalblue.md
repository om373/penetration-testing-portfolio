# Blue — EternalBlue (MS17-010)

## Overview
Blue is a classic beginner TryHackMe machine built around **MS17-010 (EternalBlue)** — a critical, widely known Windows SMB vulnerability that allowed remote code execution on unpatched Windows systems. It's one of the most famous vulnerabilities in security history (used in the WannaCry ransomware outbreak), which makes it an essential lab for understanding real-world impact of unpatched services.

## Tools & Techniques Used
- **Nmap** (`-sV -sC -O`) — scanned the target to identify open ports, service versions, and the operating system (Windows Server 2012 R2).
- **Nmap NSE vuln scripts** (`--script vuln`) — ran vulnerability-detection scripts against the target to confirm it was susceptible to the known SMB vulnerability.
- **Metasploit Framework** — used the `exploit/windows/smb/ms17_010_eternalblue` module to exploit the confirmed vulnerability and gain a shell on the machine.
- **hashdump** — once inside, dumped the Windows password hashes from the system.
- **John the Ripper** (`--format=NT`) — cracked the dumped NT hashes to recover the plaintext password.

## What I Did
1. Scanned the target with Nmap to identify it as a Windows Server 2012 R2 host with SMB exposed.
2. Confirmed the MS17-010 vulnerability using Nmap's vulnerability scripts.
3. Used Metasploit's EternalBlue module to exploit the SMB service and land a shell.
4. Ran `hashdump` to extract the local password hashes.
5. Cracked the hashes offline with John the Ripper to recover the account password.

## Key Takeaway
This lab shows exactly why patch management matters — EternalBlue was patched by Microsoft, yet unpatched systems caused massive real-world damage (WannaCry). It also reinforced the full loop of a compromise: exploit → gain access → dump credentials → crack them for further use (e.g., lateral movement in a real network).
