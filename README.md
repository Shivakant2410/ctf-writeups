# CTF Writeups & Offensive Security Methodology

> A structured collection of CTF writeups, penetration testing methodology guides, and cheat sheets demonstrating offensive security problem-solving and structured thinking.

## About

This repository documents my journey through various CTF platforms and security challenges. Each writeup follows a consistent methodology — **Reconnaissance → Enumeration → Exploitation → Privilege Escalation** — reflecting the structured approach required in professional offensive security engagements.

The goal is not just to show *what* was done, but to explain *why* each step was taken. Understanding the reasoning behind each decision is what separates a script kiddie from a penetration tester.

---

## Writeups by Platform

### HackTheBox

| Machine | Difficulty | OS | Key Skills | Writeup |
|---------|-----------|-----|-----------|---------|
| Bashed | Easy | Linux | Webshell, Cron exploitation | [Link](hackthebox/easy/bashed/README.md) |
| Nibbles | Easy | Linux | CMS exploitation, Sudo misconfiguration | [Link](hackthebox/easy/nibbles/README.md) |
| Sau | Medium | Linux | SSRF, Service misconfiguration | [Link](hackthebox/medium/sau/README.md) |

### TryHackMe

| Room | Difficulty | Key Skills | Writeup |
|------|-----------|-----------|---------|
| OWASP Top 10 | Beginner | Web vulnerability fundamentals | [Link](tryhackme/beginner/owasp-top10/README.md) |
| Inclusion | Beginner | LFI/RFI, PHP wrappers | [Link](tryhackme/beginner/inclusion/README.md) |

---

## Methodology

Structured methodology is the backbone of effective penetration testing. Without it, you're just guessing.

| Document | Description |
|----------|-------------|
| [Master Methodology](methodology/README.md) | Complete penetration testing methodology from recon to reporting |
| [Recon Checklist](methodology/recon-checklist.md) | Step-by-step reconnaissance checklist with commands |
| [Web Pentest Checklist](methodology/web-pentest-checklist.md) | Web application testing methodology and test cases |
| [Linux Privilege Escalation](methodology/priv-esc-linux.md) | Comprehensive Linux privesc guide with real examples |
| [Windows Privilege Escalation](methodology/priv-esc-windows.md) | Comprehensive Windows privesc guide with real examples |

---

## Tools Reference

| Document | Description |
|----------|-------------|
| [Security Tools Reference](tools-reference/README.md) | Detailed guide for recon, web testing, exploitation, and post-exploitation tools |
| [Pentesting Cheat Sheet](cheatsheets/README.md) | Copy-paste ready commands for reverse shells, file transfers, encoding, and more |

---

## Stats

| Metric | Count |
|--------|-------|
| HackTheBox Machines | 3 |
| TryHackMe Rooms | 2 |
| Total Writeups | 5 |
| Methodology Guides | 5 |
| Reference Documents | 2 |

---

## Methodology Overview

Every engagement follows a structured approach:

```
1. Reconnaissance    → Gather information passively and actively
2. Enumeration       → Identify attack surface and potential vectors
3. Exploitation      → Exploit identified vulnerabilities for initial access
4. Privilege Escalation → Escalate from low-privilege to root/SYSTEM
5. Post-Exploitation → Persist, pivot, and extract data
6. Reporting         → Document findings with impact and remediation
```

The key principle: **Enumeration is never done.** When you're stuck, enumerate more. The vulnerability is always there — you just haven't found it yet.

---

## Disclaimer

All activities documented in this repository were performed in authorized lab environments (HackTheBox, TryHackMe, VulnHub). The techniques described should only be used against systems you have explicit authorization to test. Unauthorized access to computer systems is illegal.

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2024

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
