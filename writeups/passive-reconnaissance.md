# Passive Reconnaissance

## Overview
Passive reconnaissance means gathering information about a target **without directly interacting with it** — no packets sent to the target's systems, no scans. Everything comes from third-party, publicly available sources. This matters because it leaves no trace on the target's side; they have no way to detect that they're being looked into.

## Tools & Techniques Used
- **WHOIS lookups** — checked domain registration information (who owns a domain, when it was registered, associated contacts/organizations where available).
- **dig / nslookup** — queried DNS records to learn about a domain's infrastructure (mail servers, subdomains, hosting provider hints) without touching the target directly — these queries go to DNS servers, not the target itself.
- **Shodan** — searched a search engine for internet-connected devices/services to see what's already been indexed publicly about a target's exposed infrastructure.
- **DNSDumpster** — used to map a domain's DNS footprint and visualize related subdomains and hosts.

## What I Did
Worked through gathering as much information as possible about a target domain purely from external, indirect sources — DNS records, WHOIS data, and internet-wide scanning search engines like Shodan — without sending a single request to the target's own servers.

## Key Takeaway
Passive recon is always the first step in a real engagement because it's completely stealthy. A huge amount of useful information (infrastructure, technology stack, exposed services) is often already public — you just have to know where to look before ever "knocking on the door."
