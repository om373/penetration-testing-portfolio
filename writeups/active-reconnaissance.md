# Active Reconnaissance

## Overview
Unlike passive recon, **active reconnaissance** means directly interacting with the target system — sending it traffic, probing its services. It gives much more detailed and accurate information than passive methods, but at the cost of leaving traces the target could detect (e.g., in logs or via an IDS).

## Tools & Techniques Used
- **Nmap** — used to directly scan the target's ports and services to see what's actually open and running.
- **Netcat** — used to manually connect to open ports/services and interact with them directly (banner grabbing, testing service responses).
- **Telnet** — used similarly, to manually connect to and interact with plaintext services and read their responses directly.

## What I Did
Directly probed a target machine's open ports and services to identify exactly what was running and its version, then manually connected to specific services with Netcat/Telnet to read their banners and confirm details Nmap had suggested — connecting the dots between an automated scan and manual verification.

## Key Takeaway
Active recon trades stealth for accuracy. In a real engagement you balance the two: passive first to stay quiet, then active recon (carefully, and only with proper authorization) once you need the precise, ground-truth detail that only direct interaction can give you.
