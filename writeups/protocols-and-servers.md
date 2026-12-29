# Protocols and Servers (1 & 2)

## Overview
These rooms cover the core network protocols and server types that underpin almost everything on the internet — understanding *how* services like web servers, mail, and file transfer actually communicate is essential before trying to attack or defend them.

## Tools & Concepts Used
- **HTTP/HTTPS** — how web servers and clients communicate, and the difference encryption makes.
- **FTP** — file transfer protocol basics, including how anonymous/misconfigured FTP servers can leak access.
- **SMTP/POP3/IMAP** — the protocols behind how email is sent and retrieved.
- **DNS** — how domain names get resolved into IP addresses.
- **Netcat / Telnet** — used to manually connect to these services and observe their raw protocol responses, rather than relying only on theory.

## What I Did
Went through each major protocol's purpose, default ports, and typical behavior, then used Netcat/Telnet to manually connect to live services and see the raw protocol exchange happening — turning abstract protocol theory into something I actually watched happen on screen.

## Key Takeaway
You can't effectively attack or secure a service you don't understand the protocol of. Knowing what "normal" looks like for a protocol (default ports, expected banners, typical responses) is what makes it possible to spot something abnormal or misconfigured later during a real assessment.
