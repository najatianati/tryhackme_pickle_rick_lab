# Lab 5: Penetration Testing Report — Pickle Rick CTF

**Course:** IKB21403 Vulnerability Analysis  
**Platform:** TryHackMe (`Pickle Rick` Room)  
**Student:** Najati Anati Binti Mohd Yunus (`5222610054`) (`L01-B02`)  
**Date:** November 21, 2026  
**Status:** Completed  

---

## Overview

This repository contains the penetration testing documentation for the **Pickle Rick** Capture The Flag (CTF) challenge on TryHackMe. The objective of this lab was to follow a structured penetration testing methodology—covering network reconnaissance, web enumeration, authentication, command-filter bypass, and Linux privilege escalation—to obtain root access and recover all three target flags.

---

## Lab Environment

| Component | Details |
|---|---|
| **Target Platform** | TryHackMe — Pickle Rick |
| **Target IP Address** | `10.48.186.192` |
| **Attacker VPN IP** | `192.168.188.13` (OpenVPN) |
| **Open Services** | `22/tcp` (OpenSSH 8.2p1), `80/tcp` (Apache httpd 2.4.41) |
| **Tools Used** | OpenVPN, Nmap, Web Browser (Source Inspection), Linux CLI (`less`, `sudo`) |

---

## Attack Methodology Summary

1. **Reconnaissance & Scanning:** Connected via OpenVPN, verified target reachability (`ping`), and ran `Nmap` to identify open ports `22` (SSH) and `80` (HTTP).
2. **Web Enumeration:** Inspected the landing page HTML source to recover the username (`R1ckRul3s`) and checked `/robots.txt` to discover the password string (`Wubbalubbadubdub`).
3. **Initial Access & Filter Evasion:** Logged into `/login.php` to access the `portal.php` command panel as `www-data`, bypassing blocked commands (`cat`) using `less`.
4. **Privilege Escalation to Root:** Verified passwordless `sudo` permissions (`sudo -l` and `sudo id`) for `www-data`, allowing full root-level access to `/root/3rd.txt`.

---

## Summary of Captured Flags

| Ingredient | Flag Value | Recovery Method |
|---|---|---|
| **First Ingredient** | `mr. meeseek hair` | Extracted from `/var/www/html/Sup3rS3cretPickl3Ingred.txt` using `less` |
| **Second Ingredient** | `1 jerry tear` | Retrieved from `/home/rick/second ingredients` via command panel |
| **Third Ingredient** | `fleeb juice` | Escalated privileges via passwordless `sudo` and read `/root/3rd.txt` |

---

## Full Lab Report & Evidence

All step-by-step procedures, commands, and inline screenshots are documented directly in Markdown:

**[Full Lab 5 Report (`pickle_rick_lab_report.md`)](./pickle_rick_lab_report.md)**
