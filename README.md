# Penetration Test Report — Evaluation Test 2024

- **Target:** Evaluation Test 2024 (.ova lab environment)
- **Tester:** Sufia TheSecureDev
- **Date:** April 2026
- **Type:** System Penetration Test (VAPT)

## Summary

Full system penetration test on a vulnerable Debian Linux server.
Achieved complete root compromise via:
- Unauthenticated RCE through distccd (CVE-2004-2687)
- Local Privilege Escalation via Dirty COW (CVE-2016-5195)

## Attack Chain
Nmap → distccd found → Metasploit RCE → Shell (uid=106) → LinPEAS → Dirty COW → Root (uid=0) → SSH Persistence


## Key Findings

| Vulnerability | CVE | Severity |
|---|---|---|
| distccd Unauthenticated RCE | CVE-2004-2687 | Critical |
| Dirty COW Privilege Escalation | CVE-2016-5195 | Critical |
| Credential Reuse (POP3/SSH) | — | High |
| Exposed Mail Service (POP3) | — | Medium |

## Report

📄 [Download Full PDF Report](./Evaluaiton_test_2024_ova_pentest-Sufia.pdf)

## Full Writeup

📖 Click to Read the full step-by-step technical article on Medium:
[A Full System Penetration Test on a Linux Server (Evaluation Test 2024)](https://sufia-thesecuredev.medium.com/a-full-system-penetration-test-on-a-linux-server-evaluation-test-2024-e11bf3fbdcbc)

## Disclaimer

This assessment was performed in an isolated lab environment for educational purposes only.
Always conduct penetration testing only on systems you own or have explicit written authorization to test.
