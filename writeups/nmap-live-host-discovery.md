# Nmap: Live Host Discovery

## Overview
Before scanning ports or services, the very first question in any network assessment is: **which hosts on this network are actually alive?** This room covers Nmap's host discovery techniques — the methods it uses to figure out which IP addresses have a live system behind them.

## Concepts & Techniques Covered
- **ARP requests** — on a local network, Nmap uses ARP (Address Resolution Protocol) to reliably discover live hosts, since every device must respond to ARP to communicate at all.
- **ICMP Echo** — the classic "ping" request, used to check if a host responds.
- **ICMP Timestamp & ICMP Address Mask requests** — alternative ICMP-based probes that can find hosts even when regular ping (Echo) is blocked by a firewall.
- **CIDR notation** — used to define IP ranges to scan (e.g., `192.168.1.0/24` for a whole subnet) instead of scanning one address at a time.

## What I Did
Learned how Nmap picks a discovery method depending on whether the target is on the same local network or across a router, and practiced defining scan ranges using CIDR notation to sweep an entire subnet for live hosts before moving on to detailed port scanning.

## Key Takeaway
Host discovery is the "map the territory before exploring it" step. Skipping it means wasting time scanning IPs that don't even have a machine behind them — and understanding *why* ARP works locally but ICMP is needed remotely is key to knowing which method to use in different network positions.

*(Next up: TCP SYN/ACK and UDP-based ping techniques — the logical continuation of this topic.)*
