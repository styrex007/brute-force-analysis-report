# Incident Response Case Study: Web Host Compromise & Brute Force Analysis

## Project Overview
This repository contains a professional **Security Incident Report** documenting the investigation, technical analysis, and remediation strategies for a simulated security event involving a compromised web host asset (`yummyrecipesforme.com`). 

The objective of this project is to analyze network traffic captures, reverse-engineer an attacker's chronological workflow, document systemic system vulnerabilities, and provide actionable system-hardening strategies using standard cybersecurity frameworks and professional, objective terminology.

---

## Scenario Summary
An unauthorized threat actor executed a successful brute-force attack against an administrative web host account by repeatedly testing known factory default credentials. Upon gaining authenticated access, the attacker:
1. Changed administrative credentials to lock out the legitimate website owner.
2. Injected a malicious JavaScript function into the web application's production source code.
3. Deceived visiting users with dynamic prompts forcing the download of a malicious executable file.
4. Programmatically redirected infected client machines to a lookalike malicious command-and-control (C2) domain (`greatrecipesforme.com`), significantly degrading local client machine performance.

---

## Repository Structure
* 📄 **`Security_Incident_Report_Portfolio.pdf`**: The finalized, executive-ready PDF report featuring high-end styling, clean visual hierarchies, and professional structural layouts.
* 📝 **`README.md`**: Instant, markdown-formatted version of the complete incident documentation for rapid portfolio review.

---

# 📋 Security Incident Report

## Section 1: Network Protocol Identification
Based on live packet captures and network traffic logs analyzed during sandbox detonation, two primary **Application Layer** protocols facilitated the connection between the user and the compromised endpoints:

* **DNS (Domain Name System)**: Utilized initially to query automated DNS servers (e.g., `dns.google.domain`) to translate human-readable URLs into standard IPv4 addresses. This was recorded for both the target domain (`yummyrecipesforme.com` $
ightarrow$ `203.0.113.22`) and the malicious redirection site (`greatrecipesforme.com` $
ightarrow$ `192.0.2.17`).
* **HTTP (Hypertext Transfer Protocol)**: Utilized to handle unencrypted web traffic over port 80. The protocol executed the raw `GET / HTTP/1.1` requests to pull down the compromised web content and initiated the payload delivery mechanism onto the client machines.

---

## Section 2: Incident Documentation

### 🔍 Incident Description
A disgruntled former employee executed a successful brute force attack against the administrative account of the web host for `yummyrecipesforme.com`. The threat actor easily bypassed authentication because the host system remained configured with weak, well-known factory default passwords. Furthermore, the web server completely lacked basic perimeter security rate-limiting mechanisms or automated lockout controls to intercept persistent, high-frequency credential-guessing loops.

### 💥 Attacker Actions & System Impact
Immediately upon establishing authenticated access to the web host admin panel, the threat actor altered the administrative password credentials, intentionally locking the legitimate website owner out of the management system. 

The attacker then manipulated the web application's production source code, injecting an unauthorized JavaScript function. This script generated a forced, on-screen prompt deceiving visiting consumers into downloading an executable payload disguised as an urgent web browser update or cooking asset.

### 🛡️ Discovery & Technical Analysis
The security incident was discovered reactively after multiple corporate customers opened helpdesk support tickets reporting degraded client-side machine performance and suspicious asset download triggers. 

Security analysts promptly contained the threat profile and investigated within an isolated sandbox testing environment. By mapping out live traffic logs using the `tcpdump` protocol analyzer, analysts successfully verified that running the downloaded file executed an automated browser redirection script routing cleartext traffic away from the legitimate site directly to a malicious lookalike infrastructure hosted at `greatrecipesforme.com`.

---

## Section 3: Security Remediation Recommendations

To mitigate the architectural vulnerabilities exploited during this incident and properly harden administrative entry points against automated brute force vectors, the following controls should be implemented immediately:

### 1. Primary Remediation: Enforcing Multi-Factor Authentication (MFA/2FA)
* **Mechanism**: Implement mandatory Multi-Factor Authentication across all administrative panels, web host backends, and remote access shells.
* **Effectiveness**: MFA adds an out-of-band layer of cryptographic validation that eliminates single-password dependency. Even if an attacker automates a brute force routine to guess a password, access is explicitly blocked without a secondary, time-sensitive verification token (such as a TOTP hardware key or push notification) generated exclusively on an authorized physical device held by the administrator.

### 2. Secondary Control: Account Lockout Thresholds & Rate Limiting
* **Mechanism**: Configure strict threshold-based account lockouts (e.g., locking accounts for 30 minutes after 3–5 consecutive failed login attempts). Combine this with network-level rate limiting on the `/admin` route.
* **Effectiveness**: This control artificially cuts off high-frequency automated tools and dictionary attacks. By limiting the speed and number of guesses an IP address can make, it transforms an attack that would take minutes into one that would take months, making brute forcing highly impractical for threat actors.

---

## Skills Demonstrated
* **Network Traffic Analysis**: Reading raw packet captures, parsing timestamps, and extracting application layer routing data.
* **Incident Response & Triage**: Investigating threat profiles inside sandbox testing environments using protocol analyzers (`tcpdump`).
* **Technical Writing & Documentation**: Authoring structured, non-emotional, data-driven security reports mapped to root causes.
* **Defensive System Hardening**: Designing architectural remediation plans centered around Multi-Factor Authentication and account rate-limiting.
