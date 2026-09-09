# Web Application Security Fundamentals

## Overview
This set of rooms (Content Discovery, Walking An Application, Modern Web Stacks, Web Server Attacks I & II) builds the foundation for web application penetration testing — understanding how a modern web app is structured and how to systematically explore/attack it, before getting into specific vulnerability classes.

## Key Topics Covered
- **Content Discovery** — finding pages, directories, and files not linked from the visible site, using both manual techniques (robots.txt, sitemap.xml, comments in page source) and automated tools like `gobuster`.
- **Walking An Application** — manually exploring a web app's full functionality (forms, cookies, parameters, user roles) to build a complete picture before testing, rather than attacking blind.
- **Modern Web Stacks** — understanding how today's web apps are typically built (front-end frameworks, back-end APIs, databases) and how that structure affects where vulnerabilities tend to appear.
- **Web Server Attacks I & II** — common web server-level issues, such as misconfigurations, default credentials/pages, and outdated server software with known vulnerabilities.

## What I Did
Worked through structured web app exploration: using both manual inspection and automated content discovery to map an application fully, then studied how modern web architectures and common server misconfigurations create attack surface — building the mental map needed before testing specific vulnerability classes like SQLi or XSS.

## Key Takeaway
Web app testing starts with mapping, not attacking. A huge percentage of real findings come from content discovery (unlinked admin panels, backup files, exposed configs) and understanding the stack well enough to know where to actually look.
