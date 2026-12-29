# Networking Foundations (CCNA 200-301)

## Overview
Before touching any offensive security tool, I spent time building a solid networking foundation through CCNA 200-301 material. This isn't a pentesting lab — it's the theory that everything else in this portfolio actually depends on. You can't understand *why* a port scan works, or *why* a man-in-the-middle attack is possible, without understanding how traffic actually moves across a network.

## Key Concepts Covered
- **OSI & TCP/IP models** — the layered way network communication is structured, from physical cabling up to the application. This is the mental map I still use to figure out "at which layer is this attack/tool operating?"
- **IP addressing & subnetting** — how devices are addressed and grouped into networks. Directly useful later for reading Nmap's CIDR notation and scoping a scan correctly.
- **Switching & routing basics** — how traffic moves inside a local network (switches) versus between different networks (routers).
- **VLANs** — logically separating a physical network into isolated segments, relevant to understanding network segmentation as a security control.
- **Basic network security concepts** — ACLs, NAT, and the general idea of controlling *what* traffic is allowed *where*.

## Why This Matters for Pentesting
Every offensive technique I've done since — Nmap host discovery, protocol enumeration, active/passive recon — is really just "using networking knowledge in reverse." A pentester who doesn't understand normal network behavior can't recognize what's abnormal, or exploitable.

## Key Takeaway
CCNA gave me the vocabulary and mental model for how a network *should* behave. Every hands-on room I've done since then has been about learning how attackers make it behave differently.
