# Burp Suite (Basics, Repeater, Intruder, Extensions)

## Overview
Burp Suite is the industry-standard tool for web application penetration testing. It works as an intercepting proxy — sitting between the browser and the target web app — letting a tester see, capture, and modify every request and response instead of only interacting through the browser's normal UI.

## Tools & Modules Used
- **Proxy (Basics)** — intercepting live HTTP requests/responses between browser and server to inspect and modify traffic before it's sent.
- **Repeater** — takes a single captured request and lets you resend it repeatedly with manual edits, ideal for testing how a specific parameter or field responds to different input.
- **Intruder** — automates sending many variations of a request (e.g., testing a list of possible values/payloads against one parameter), useful for tasks like brute-forcing or fuzzing input fields.
- **Extensions** — Burp's plugin system (via the BApp Store), which adds extra functionality on top of the core tool for specialized testing needs.

## What I Did
Practiced intercepting live web traffic through Burp's proxy, then used Repeater to manually manipulate and resend specific requests to observe how the application responded to edited input, and used Intruder to automate testing multiple payloads against a target parameter.

## Key Takeaway
Burp Suite turns web app testing from "guessing in the browser" into precise, repeatable request manipulation. Repeater and Intruder specifically are what make manual testing of individual vulnerabilities (like the ones in the next room) actually practical.
