# Web Application Vulnerabilities I (SQLi, CSRF, XSS, SSRF, IDOR)

## Overview
This module covers the introductory versions of the most common web application vulnerability classes — the ones that appear constantly in real-world bug bounty reports and pentest findings.

## Key Vulnerabilities Covered
- **SQL Injection (SQLi)** — inserting malicious input into a database query through a vulnerable input field, allowing an attacker to manipulate the query (e.g., extract data the app never intended to expose). Paired with **Database SQL Basics** to understand the underlying query structure being manipulated.
- **Cross-Site Request Forgery (CSRF)** — tricking a logged-in user's browser into unknowingly sending a malicious request to a site they're authenticated on, since the browser automatically attaches the user's session/cookies.
- **Cross-Site Scripting (XSS)** — injecting malicious JavaScript into a page that then runs in another user's browser; covered specifically **Reflected XSS**, where the injected script comes from the current request (e.g., a URL parameter) and is immediately reflected back in the response.
- **Server-Side Request Forgery (SSRF)** — tricking a server into making a request on the attacker's behalf to a location it shouldn't (e.g., internal-only services), abusing the server's own trust/network position.
- **Insecure Direct Object Reference (IDOR)** — accessing another user's data by directly changing an identifier (like an ID in a URL) when the application fails to properly check whether the requester is actually authorized to view that specific object.

## What I Did
Studied each vulnerability's root cause and tested introductory examples of each in a lab environment — connecting each one back to the same underlying theme: **the application trusted input or a request that it should have validated first.**

## Key Takeaway
Almost every vulnerability in this module boils down to one root cause: **missing or broken trust validation** — of user input (SQLi, XSS), of a request's origin (CSRF), of a server-side request's destination (SSRF), or of a user's authorization to an object (IDOR). Recognizing that shared pattern is more useful long-term than memorizing each vulnerability separately.
