# Cyber Kill Chain

## Overview
The Cyber Kill Chain is a framework (developed by Lockheed Martin) that breaks down a cyberattack into distinct stages, from initial research on a target all the way to achieving the attacker's final objective. It's used by both attackers (to plan) and defenders (to know where they can break the chain and stop an attack).

## The Stages Covered
1. **Reconnaissance** — gathering information about the target.
2. **Weaponization** — preparing a deliverable exploit/payload.
3. **Delivery** — getting that payload to the target (e.g., phishing email, malicious link).
4. **Exploitation** — triggering the vulnerability to execute the attacker's code.
5. **Installation** — establishing persistence on the compromised system.
6. **Command & Control (C2)** — setting up a channel for the attacker to remotely control the compromised system.
7. **Actions on Objectives** — the attacker achieves their actual goal (data theft, disruption, etc.).

## What I Did
Studied each stage of the framework and how it maps to real-world attack scenarios, and connected it back to my own hands-on labs — recognizing that rooms like "Guided Pentest: Infrastructure" were really a compressed, ethical version of this exact chain (recon → exploitation → post-exploitation).

## Key Takeaway
The Kill Chain's real value is defensive: an attack only has to be stopped at **one** stage to fail entirely. This reframes security thinking from "how do I stop the attacker" to "which of these 7 links can I break," which is a mindset that applies directly to both offensive and defensive security roles.
