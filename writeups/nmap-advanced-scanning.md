# Nmap: Advanced Scanning & Post-Port-Scan Techniques

## Overview
This builds directly on the earlier "Live Host Discovery" room, moving from *finding* hosts into more advanced **Nmap scanning techniques** and what to do with the results once ports are found — the deeper, more precise side of using Nmap in a real assessment.

## Concepts & Techniques Covered
- **Advanced scan types** — techniques beyond a basic TCP connect scan, such as SYN scans, which are faster and stealthier since they don't complete the full TCP handshake.
- **Timing templates** — controlling scan speed (`-T0` to `-T5`) to balance speed against stealth/reliability.
- **NSE (Nmap Scripting Engine)** — using Nmap's built-in scripts for tasks like service enumeration and vulnerability checks, going beyond a plain port scan.
- **Post-port-scan analysis** — once ports/services are identified, using that information (service name + version) to search for known vulnerabilities, which is the direct bridge into the exploitation phase.
- **Output formats** — saving scan results (e.g., normal, XML, grepable) so they can be reviewed or fed into other tools later instead of only appearing on screen once.

## What I Did
Practiced running more advanced and targeted Nmap scans, using NSE scripts for deeper enumeration, and working through what actually comes *after* a scan — turning a list of "open port + version" into a shortlist of possible vulnerabilities worth investigating further.

## Key Takeaway
A basic scan just tells you what's open. The real skill is in advanced scanning (getting accurate, detailed data efficiently) and knowing what to do with that data afterward — Nmap results are the input, not the output, of a real assessment.
