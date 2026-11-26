## Overview

This lab focused on identifying software installed on a system, determining whether it was fully patched, and researching publicly known vulnerabilities.

The goal was to answer three questions:

1. What software is installed?
2. Is the software up-to-date?
3. Are there known vulnerabilities affecting the software?

---

# Vulnerability Management

## What is Vulnerability Management?

Vulnerability management is the continuous process of:

1. Identifying assets
2. Identifying vulnerabilities
3. Assessing risk
4. Applying mitigations
5. Verifying remediation

Organizations perform vulnerability management continuously because new vulnerabilities are discovered every day.

---

# Why Vulnerability Management Matters

Even a fully configured system can become insecure if software is not updated.

Attackers often exploit:

- Unpatched operating systems
- Outdated applications
- Misconfigured services
- Forgotten software

A system is only as secure as its weakest component.

---

# Asset Management

## What is an Asset?

An asset is anything that has value to an organization.

Examples:

- Computers
- Servers
- Applications
- Databases
- User accounts
- Network devices

---

## Why Asset Inventory Matters

Before defending a system, you must know what exists.

You cannot:

- Patch unknown software
- Monitor unknown systems
- Secure forgotten services

This idea is often summarized as:

> "You cannot secure what you do not know you have."

---

# Software Inventory

## What is a Software Inventory?

A software inventory is a list of installed software and versions.

Examples from the report included:

- Browsers
- OpenSSH
- Python
- Databases
- Development tools
- VPN software

A software inventory acts as the foundation of vulnerability management.

---

# Patch Management

## What is a Patch?

A patch is a software update intended to:

- Fix bugs
- Improve stability
- Add features
- Correct security vulnerabilities

---

## What is Patch Management?

Patch management is the process of:

1. Identifying available updates.
2. Evaluating risk.
3. Testing updates.
4. Deploying updates.
5. Verifying successful installation.

---

# Why Systems Are Patched

Security vulnerabilities are frequently discovered after software is released.

Once a vulnerability becomes public:

- Vendors develop fixes.
- Attackers study the vulnerability.
- Exploits may become available.

Organizations that fail to patch become increasingly vulnerable over time.

---

# Vulnerabilities

## What is a Vulnerability?

A vulnerability is a weakness that could allow:

- Unauthorized access
- Information disclosure
- Code execution
- Privilege escalation
- Denial of service

Not every vulnerability is actively exploited, but every vulnerability increases risk.

---

# CVE

## What is a CVE?

CVE stands for:

**Common Vulnerabilities and Exposures**

Each publicly disclosed vulnerability is assigned a unique identifier.

Example:

```text
CVE-2026-12345
```

Benefits:

- Standardized identification
- Easier communication
- Consistent reporting
- Vendor-independent references

---

# CVSS

## What is CVSS?

CVSS stands for:

**Common Vulnerability Scoring System**

It provides a standardized severity rating.

Common ranges:

| Score | Severity |
|---------|----------|
| 0.0 - 3.9 | Low |
| 4.0 - 6.9 | Medium |
| 7.0 - 8.9 | High |
| 9.0 - 10.0 | Critical |

CVSS helps organizations prioritize remediation efforts.

---

# Public Vulnerability Databases

## NVD

National Vulnerability Database

Provides:

- CVE information
- Severity ratings
- Technical details
- References

---

## CVE Database

Provides official vulnerability identifiers and references.

---

## Vendor Advisories

Software vendors publish:

- Security bulletins
- Patch information
- Workarounds
- Risk assessments

---

# Common Vulnerability Categories

## Remote Code Execution (RCE)

Allows attackers to execute code remotely.

Generally considered one of the most dangerous vulnerability types.

---

## Privilege Escalation

Allows a user to gain permissions beyond those originally granted.

Examples:

- User → Administrator
- Application → System

---

## Information Disclosure

Exposes data that should remain private.

Examples:

- Memory leaks
- Credential disclosure
- Internal system information exposure

---

## Denial of Service (DoS)

Disrupts normal operation of a service.

The goal is often availability loss.

---

## Use-After-Free

A memory management vulnerability where software accesses memory that has already been released.

Consequences may include:

- Program crashes
- Information disclosure
- Code execution

Several vulnerabilities found during the lab fell into this category.

---

# Risk Prioritization

Not all software carries equal risk.

The report selected software that:

- Is used frequently
- Provides critical functionality
- Exposes network services
- Increases attack surface

Examples:

- Browsers
- OpenSSH
- VPN software
- Databases
- Development tools

---

# Attack Surface

## What is Attack Surface?

Attack surface refers to all possible points where an attacker may interact with a system.

Examples:

- Open ports
- Network services
- Web applications
- Installed software
- Remote access services

Generally:

> More software means a larger attack surface.

Reducing unnecessary software reduces risk.

---

# Security Principles Demonstrated

## Continuous Security

Security is not a one-time activity.

New vulnerabilities are discovered continuously.

Organizations must:

- Monitor advisories
- Review vulnerabilities
- Apply patches
- Reassess risk

---

## Defense in Depth

Systems should not rely on a single security measure.

Examples include:

- Firewalls
- Authentication
- Patching
- Monitoring
- Access controls

Together these layers reduce overall risk.

---

## Risk-Based Prioritization

Resources are limited.

Organizations typically patch:

1. Critical vulnerabilities first.
2. Internet-facing services second.
3. Lower-risk systems afterward.

---

# Vulnerability Management Lifecycle

A commonly used workflow is:

```text
Asset Discovery
        ↓
Software Inventory
        ↓
Patch Assessment
        ↓
Vulnerability Research
        ↓
Risk Analysis
        ↓
Remediation
        ↓
Verification
        ↓
Repeat
```

This cycle never truly ends.

---

# Real-World Security Applications

These concepts are used in:

## Security Operations

Tracking vulnerable systems.

## Vulnerability Management Teams

Prioritizing security fixes.

## Penetration Testing

Identifying outdated software.

## Incident Response

Determining whether known vulnerabilities contributed to a breach.

## Compliance

Meeting security requirements such as:

- ISO 27001
- NIST
- PCI-DSS

---

# Key Takeaways

- You cannot secure assets that you do not know exist.
- Software inventories are fundamental to security.
- Vulnerabilities are weaknesses that increase risk.
- Public databases provide information about known vulnerabilities.
- CVEs provide standardized vulnerability identifiers.
- CVSS provides a standardized severity score.
- Patch management reduces exposure to known attacks.
- Outdated software is a common attack vector.
- Risk should be prioritized based on impact and exposure.
- Vulnerability management is an ongoing process rather than a one-time task.

---

# One-Sentence Summary

Effective cybersecurity begins with knowing what assets exist, understanding their vulnerabilities, and maintaining a disciplined patch management process to minimize exposure to known security weaknesses.

---

**This summary was created with the assistance of a generative AI.**