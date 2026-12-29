# Web Application Security Assessment — OWASP Juice Shop (VAPT)

A structured, non-destructive **black-box security assessment** of a cloud-hosted [OWASP Juice Shop](https://owasp.org/projects/juice-shop) deployment (`juice-shop.herokuapp.com`). The review evaluated the external attack surface through passive reconnaissance, technology fingerprinting, port scanning, SSL/TLS analysis, HTTP security header inspection, and automated vulnerability scanning.

> **Scope & Authorization:** Assessment was strictly non-destructive against an intentionally vulnerable training application. DoS attacks, brute-force attempts, data modification, and exploit chaining were explicitly out of scope.

## Assessment Overview
- **Target:** `juice-shop.herokuapp.com` (Heroku / AWS `eu-west-1` PaaS deployment)
- **Methodology:** Black-Box, Non-Destructive Scanning
- **Testing Environment:** Kali Linux

### In-Scope Activities
- Passive reconnaissance (`WHOIS`, `nslookup`)
- Technology stack fingerprinting (`Wappalyzer`)
- Full TCP port scanning & service enumeration (`Nmap`)
- SSL/TLS cipher & protocol evaluation (`Nmap ssl-enum-ciphers`)
- Manual & automated HTTP security header analysis (`curl`, `Nikto`)
- Automated web vulnerability scanning (`OWASP ZAP`)
- Risk categorization & defensive remediation mapping

## Key Reconnaissance & Infrastructure Findings
- **DNS & Hosting:** Subdomain inherits `herokuapp.com` registration (Salesforce.com, Inc. via MarkMonitor) with DNSSEC enabled. Resolves to multiple AWS EC2 IP addresses indicating load-balanced cloud infrastructure.
- **Tech Stack:** Angular (`v20.3.15`), Zone.js, jQuery (`v2.2.4`), Material Design Lite (`v1.3.0`), Node.js/TypeScript backend on Heroku, behind Cloudflare/CDN libraries.
- **Exposed Ports:** Full 65,535 TCP scan showed only `80/tcp` (HTTP) and `443/tcp` (HTTPS) open via `heroku-router`; all other ports filtered.
- **SSL/TLS Posture:** TLS 1.2 enabled with strong cipher suites (AES-GCM/CBC, ECDHE forward secrecy, RSA 2048-bit key), compression disabled, and **no deprecated SSL/TLS protocols** (rated `A`).

## Vulnerability Findings & Risk Summary

| Finding | Severity | Impact | Priority | Recommended Fix |
| :--- | :--- | :--- | :--- | :--- |
| **CSP Header Not Set** | Medium | Increases exposure to XSS and content injection | High | Implement a strict `Content-Security-Policy` header (e.g., `default-src 'self'`) |
| **Cross-Domain Misconfiguration (CORS)** | Medium | `Access-Control-Allow-Origin: *` allows untrusted origins | High | Restrict CORS to trusted domains or remove unnecessary CORS headers |
| **HTTPS Content Available via HTTP** | Low | Possible protocol downgrade exposure | Medium | Enforce HTTPS redirects across all endpoints |
| **HSTS Header Not Set** | Low | No browser-enforced HTTPS (`Strict-Transport-Security`) | Medium | Enable HSTS header on all HTTPS responses |
| **Cross-Domain JS Source File Inclusion** | Low | Third-party CDN/script dependency risk | Medium | Use Subresource Integrity (SRI) and minimize external scripts |
| **Timestamp Disclosure (Unix)** | Low | Minor information leakage | Medium | Strip unnecessary metadata from responses |
| **robots.txt `/ftp/` Disclosure** | Informational | Aids attacker reconnaissance | Low | Remove sensitive paths from `robots.txt` and standardize responses |
| **HTTP Compression (`deflate`)** | Informational | Conditional BREACH side-channel risk | Low | Disable compression on sensitive responses |

## Hardening Recommendations
1. **Deploy Comprehensive Security Headers:** Consistently enforce `Content-Security-Policy`, `Strict-Transport-Security`, `Referrer-Policy`, and strict CORS policies across all routes.
2. **Minimize Reconnaissance Exposure:** Remove internal path hints from `robots.txt` and standardize server response behavior.
3. **Dependency & Supply-Chain Hygiene:** Update older client-side libraries (e.g., jQuery `v2.2.4`), enforce SRI for CDN assets, and integrate automated dependency scanning.
4. **Continuous Security Monitoring:** Embed automated DAST scans into CI/CD pipelines alongside centralized logging and anomaly detection.

## Tools Used
- **Recon & Fingerprinting:** `WHOIS`, `nslookup`, `Wappalyzer`
- **Network & TLS:** `Nmap` (`-sV -p-`, `ssl-enum-ciphers`)
- **Headers & Web Scanning:** `curl`, `Nikto`, `OWASP ZAP`
- **Platform:** Kali Linux

## References
- [OWASP Juice Shop](https://owasp.org/projects/juice-shop)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP ZAP Documentation](https://www.zaproxy.org/)
- [Nmap Reference Guide](https://nmap.org/docs.html)
- [Nikto Documentation](https://cirt.net/nikto/)
