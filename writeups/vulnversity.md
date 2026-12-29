# Vulnversity — File Upload Exploitation & Privilege Escalation

## Overview
Vulnversity is a beginner TryHackMe machine that walks through a complete, small-scale attack chain: discovering a vulnerable file upload feature on a web server, using it to get a foothold on the machine, and then escalating privileges using a misconfigured SUID binary.

## Tools & Techniques Used
- **Nmap** — scanned the target to find open ports and identify the web server running on a non-standard port.
- **gobuster** — brute-forced directories on the web server and discovered an file upload page not linked from the visible site.
- **Malicious file upload** — uploaded a reverse-shell payload disguised with an allowed file extension, since the upload form only checked the file extension rather than the actual file content.
- **Netcat** — set up a listener to catch the reverse shell connection once the uploaded payload executed on the server.
- **SUID binary abuse** — after gaining an initial low-privilege shell, found a binary with the SUID bit set that could be abused to escalate to root, since SUID lets a binary run with the file owner's (root's) permissions rather than the current user's.

## What I Did
1. Scanned the target and found a web server on a custom port.
2. Used `gobuster` to discover a hidden file upload directory.
3. Bypassed the upload form's weak extension-only validation to get a web shell payload onto the server.
4. Caught the resulting reverse shell with a Netcat listener, gaining initial low-privilege access.
5. Enumerated the system for privilege escalation paths and found a SUID binary that could be leveraged to gain root.

## Key Takeaway
This machine taught me a core web security lesson: **validating a file upload by extension alone is not real validation** — checking the actual file content/type matters. It also reinforced why privilege escalation enumeration (looking for SUID binaries, misconfigurations) is a mandatory step after any initial foothold, not an afterthought.
