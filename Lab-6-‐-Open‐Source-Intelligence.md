# Lab 6: Open Source Intelligence (OSINT)

## What is OSINT?

**OSINT (Open Source Intelligence)** is the collection and analysis of publicly available information to build intelligence about a target.

Sources include:

- Search engines
- Company websites
- Social media
- DNS records
- Certificate transparency logs
- WHOIS records
- Public documents (PDFs)
- Job postings
- Public business registries

### Key Principle

> Individual pieces of information may seem harmless, but when combined they can reveal valuable intelligence for an attacker.

---

# Passive vs Active Reconnaissance

## Passive Reconnaissance

Gathering information without interacting directly with the target.

Examples:

- Google searches
- DNS lookups
- LinkedIn research
- Viewing public documents
- Using crt.sh

**Benefits:**

- Legal
- Difficult to detect
- Low risk
- Reveals significant information

## Active Reconnaissance

Direct interaction with target infrastructure.

Examples:

- Nmap scans
- Vulnerability scans
- Password guessing
- Exploitation attempts

**Exam Tip:** OSINT is primarily focused on **passive reconnaissance**.

---

# Ethical OSINT

A cybersecurity professional must:

- Stay within authorization boundaries
- Follow laws and policies
- Avoid unauthorized access
- Document findings responsibly

### Remember

> Think like an attacker, act like a professional.

If information requires:

- Authentication bypass
- Password guessing
- Exploitation
- Accessing private accounts

➡️ Stop.

---

# Infrastructure Intelligence

## Hosting Providers

Identify where services are hosted:

- AWS
- Azure
- Google Cloud

### Why it Matters

Reveals:

- Technology choices
- Cloud dependencies
- Potential attack surface

---

## DNS Records

### MX Records

Identify email infrastructure.

Can reveal:

- Microsoft 365
- Google Workspace

### SPF

Specifies which servers can send email for a domain.

Purpose:

- Prevent email spoofing

### DMARC

Defines how failed email authentication is handled.

Policies:

- `none` → monitor only
- `quarantine` → suspicious email isolated
- `reject` → suspicious email blocked

### Exam Tip

A DMARC policy of **none** provides less protection than **quarantine** or **reject**.

---

# Technology Enumeration

## Why Identify Technologies?

Attackers often look for:

- Outdated software
- Public CVEs
- Known vulnerabilities

Examples:

- React
- Next.js
- TailwindCSS
- Cloudflare

### Key Concept

> Version disclosure can help attackers identify known vulnerabilities.

---

# Certificate Transparency Logs

## crt.sh

Used to find certificates issued for a domain.

Can reveal:

- Subdomains
- Development systems
- Test environments
- Internal naming conventions

Examples:

- test.company.com
- vpn.company.com
- dev.company.com

### Defensive Lesson

Even inaccessible systems can leak useful information through their names.

---

# Subdomain Enumeration

Subdomains often reveal:

- VPN services
- Administrative portals
- Authentication systems
- Development environments
- File transfer services

### Security Principle

> Every exposed subdomain potentially increases the attack surface.

---

# Personnel & Corporate Intelligence

## Public Business Information

May reveal:

- Company registration numbers
- Physical addresses
- Executive names
- Corporate structure

### Why It Matters

Can be used for:

- Executive impersonation
- Business Email Compromise (BEC)
- Social engineering

---

## Employee Intelligence

Sources:

- LinkedIn
- Company reports
- Public PDFs

Information discovered:

- Names
- Roles
- Certifications
- Technical skills

### Security Risk

Knowing employee identities makes phishing attacks more convincing.

---

# Metadata Analysis

Public documents often contain hidden metadata:

- Author names
- Software used
- Creation dates

### Key Takeaway

> The document content may be harmless, but metadata can leak sensitive organizational information.

---

# Threat Modeling Using OSINT

A good attack scenario should answer:

### What?

What weakness exists?

### Method?

How could it be abused (high level)?

### Why?

Which OSINT findings support the scenario?

### Timing?

When would impact be greatest?

### Budget?

What resources are required?

### Impact?

What happens if successful?

---

# Information Correlation

Most OSINT value comes from combining information:

```text
LinkedIn
    +
DNS Records
    +
Public PDFs
    +
Technology Fingerprinting
    ↓
Actionable Intelligence
```
---

# Common OSINT Tools

| Tool | Purpose |
|--------|--------|
| Google Dorking | Specialized searches |
| Wappalyzer | Technology identification |
| MXToolbox | MX/SPF/DMARC lookup |
| crt.sh | Certificate transparency |
| DNSDumpster | DNS & subdomain discovery |
| WHOIS | Domain registration info |
| LinkedIn | Employee intelligence |