# Advanced Penetration Testing Techniques (Week 12 - Task 1)

## Overview
This repository contains the deliverables for **Week 12 - Task 1** of the Cyber Security Internship. Following the **Penetration Testing Execution Standard (PTES)** and **OWASP Testing Guide**, this project demonstrates advanced multi-vector exploitation inside a simulated enterprise network—chaining **API JWT Authentication Bypass**, **Internal SSRF**, and **Active Directory Kerberoasting** to achieve full domain compromise, paired with a custom Python Proof-of-Concept (PoC) exploit script and defensive mitigations.

## Repository Structure
* `docs/Advanced_Pentest_Report.md` - Complete PTES penetration testing report detailing reconnaissance, exploitation walkthroughs, risk ratings, and remediation controls.
* `poc/exploit_poc.py` - Python Proof-of-Concept exploit script automating JWT token forgery and internal SSRF vulnerability verification.

## Tools & Standards Used
* **Offensive Toolset:** Burp Suite, Metasploit Framework, Impacket (`GetUserSPNs.py`), Hashcat, Python 3
* **Standards:** Penetration Testing Execution Standard (PTES), OWASP Testing Guide (WSTG), MITRE ATT&CK
