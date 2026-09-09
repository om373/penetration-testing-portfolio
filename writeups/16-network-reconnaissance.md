# Network Reconnaissance

## Overview
This room builds on the earlier passive/active recon concepts and focuses specifically on mapping a **network** — identifying live hosts, open ports, and running services across a target network range as the first practical step of an internal or external assessment.

## Tools & Techniques Used
- **Nmap** — the primary tool used for host discovery and port/service scanning across a range of IPs.
- **CIDR ranges** — scanning whole subnets at once instead of single IPs.
- **Service/version detection** — identifying not just that a port is open, but what software and version is running behind it, which is what later gets cross-referenced against known vulnerabilities.

## What I Did
Practiced scanning a network range end-to-end: discovering which hosts were alive, then scanning those hosts for open ports and identifying the services/versions running on each — building the same kind of target map a real engagement starts with before any exploitation attempt.

## Key Takeaway
Network reconnaissance is what turns "an IP range" into "a list of real, attackable targets with known software versions." It's the direct link between recon theory and the exploitation phase — you can't pick the right exploit without knowing exactly what's running first.
