# OHsint — OSINT Investigation

## Overview
OHsint is a beginner-friendly TryHackMe room built around **OSINT (Open Source Intelligence)** — the practice of gathering information about a target using only publicly available sources, without ever touching the target's systems directly. The room simulates a real investigation: starting from a single piece of information (like a username or an image) and following the digital trail to uncover more.

## Tools & Techniques Used
- **Reverse image search** — used to trace an image back to where else it appears online, which can reveal usernames, locations, or accounts.
- **Metadata inspection** — checked file metadata (EXIF data) on an image, which can leak information like GPS coordinates or device details if not stripped.
- **Username/account correlation** — took a username found in one place and searched for it across other platforms to build a fuller picture of the target.
- **General search engine techniques** — used targeted searches to connect scattered pieces of public information.

## What I Did
Starting from minimal initial information, I worked through a chain of clues: identifying a username, pivoting to social media, and extracting metadata from an image to narrow down further details about the target. Each step built on the previous one — a core OSINT skill is knowing how one small detail (a username, a photo, an email format) can unlock the next piece of the puzzle.

## Key Takeaway
OSINT is the foundation of almost every real penetration test and red team engagement — before touching a single system, attackers (and defenders) map out what's publicly exposed. This room taught me to think like an investigator: patient, methodical, and willing to follow small leads.
