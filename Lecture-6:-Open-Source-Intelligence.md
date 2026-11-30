## Table of Contents
1. [OSINT Fundamentals](#1-osint-fundamentals)
2. [Data Vectors & Applications](#2-data-vectors--applications)
3. [Search Techniques & Tools](#3-search-techniques--tools)
4. [Passive Technical Reconnaissance](#4-passive-technical-reconnaissance)
5. [Operational Security (OPSEC)](#5-operational-security-opsec)
6. [Lab 6 Scope & Methodology](#6-lab-6-scope--methodology)

---

## 1. OSINT Fundamentals
**Definition:** _Open Source Intelligence (OSINT) is the practice of collecting, analyzing, and making decisions on publicly available, legally accessible information._

- **OSINT vs. Active Intrusions:** OSINT is strictly passive and legal—it is **not** hacking, spying, or stealing restricted data. The internet generates massive amounts of public data ("noise"); OSINT filters and aggregates disparate public data points to extract actionable intelligence ("signal") before ever touching a target server.
- **Persistent Footprint:** Once sensitive data is leaked or indexed publicly, simply deleting it from the original source is insufficient—cached copies, archives, and third-party scrapers preserve it, requiring compromised credentials or tokens to be actively invalidated.

---

## 2. Data Vectors & Applications

### Primary Intelligence Sources
| Data Vector | Examples & Artifacts | Intelligence Value |
| :--- | :--- | :--- |
| **Surface & Deep Web** | Search engines, social media (LinkedIn, Facebook, Instagram, X), forums (Reddit, Hacker News), and domain WHOIS records. | Maps employee roles, personal interests, public-facing subdomains, and historical site changes. |
| **Government & Public Records** | Court filings, patents, property records, census data, financial disclosures, and annual reports. | Reveals corporate ownership, legal disputes, physical locations, and business relationships. |
| **Grey Literature & Code** | Technical reports, whitepapers, conference proceedings, published PDFs, and public GitHub repositories. | Exposes internal software versions via file metadata, commit histories, and architectural details. |
| **Mass Media** | News broadcasts, print articles, and radio archives. | Provides timelines, public statements, and verifiable event context. |

### Sector & Adversarial Applications
| Domain / Role | Objective | Key Techniques |
| :--- | :--- | :--- |
| **Red Team (Offense)** | Pre-engagement reconnaissance without touching target infrastructure. | Mapping network footprints via public DNS records, enumerating subdomains, and identifying employees for authorized social engineering tests. |
| **Blue Team (Defense)** | Threat hunting and exposure monitoring. | Monitoring paste sites (e.g., Pastebin) for leaked credentials, tracking threat actors on dark web forums, and scanning public repositories for accidental secret leaks. |
| **Law Enforcement & BI** | Warrantless investigation and due diligence. | Tracking criminal networks, vetting M&A targets, and verifying supply chains. |
| **Journalism** | Verification and fact-checking. | Geolocating events and verifying conflict imagery using landmarks, shadows, and satellite timelines. |
| **Malicious Actors (Dark Side)** | **Target Profiling:** Identifying SysAdmins and internal stacks via LinkedIn (e.g., *"Expert in AWS"* reveals cloud infrastructure).<br>**Spear Phishing:** Tailoring lures using hobbies or recent life events posted on social media.<br>**Doxing:** Aggregating scattered data points (or leaked GPS telemetry showing daytime/nighttime stationary patterns) to expose a target's real-world identity, home, and workplace for harassment or harm. | Combining social media scraping, breach correlation, and metadata analysis. |

---

## 3. Search Techniques & Tools

### Search Engine Operators ("Google Dorking")
Search operators filter search engine indexes to uncover exposed files, directories, and specific personnel profiles:

| Operator | Example Query | Purpose |
| :--- | :--- | :--- |
| `site:` | `site:linkedin.com "project manager"` | Restricts results to a specific domain or platform. |
| `filetype:` | `filetype:pdf "confidential"` | Targets specific document formats (`.pdf`, `.docx`, `.xlsx`) indexed by crawlers. |
| `intitle:` | `intitle:"index of"` | Locates misconfigured, open web server directories listing raw files. |

- **Cross-Engine Verification:** Relying solely on Google introduces ranking bias and search-history tracking. Cross-checking across **DuckDuckGo**, **Bing**, and **Yandex** queries distinct indexes and ranking algorithms (note that privacy claims like DuckDuckGo's no-logging policy are vendor assurances rather than independently verifiable guarantees).

### Specialized OSINT Toolset
| Category | Tools | Capabilities |
| :--- | :--- | :--- |
| **Identity & Accounts** | Sherlock, Epieos | Enumerates linked social media and online accounts by username or email address. |
| **Imagery & Geolocation** | Yandex Images, Google Lens, TinEye, Google Earth, SunCalc | Performs reverse image searches, views historical satellite imagery via timeline sliders, and verifies whether shadow angles match claimed timestamps and coordinates. |
| **Domain & Web Archives** | WHOIS, DNSDumpster, The Wayback Machine | Retrieves domain registrant details and registration dates, discovers hidden/unmaintained subdomains, and recovers deleted or historical webpage versions. |
| **Metadata Extraction** | `exiftool`, `pdfinfo` | Extracts EXIF data from images (camera model, timestamp, GPS coordinates) and document properties. |
| **Tool Directories** | OSINT Framework | Curated directory categorizing specialized web-based OSINT utilities by intelligence type. |

---

## 4. Passive Technical Reconnaissance

### DNS Records as Infrastructure Intelligence
Querying public DNS records (e.g., via `dig target.is MX`, `dig target.is TXT`, `dig +short target.is NS`) reveals third-party vendors and mail security posture without probing target servers:

| Record Type | Intelligence Revealed |
| :--- | :--- |
| **MX** | Identifies the organization's email provider (e.g., Google Workspace, Microsoft 365, or self-hosted mail servers). |
| **TXT / SPF** | Lists every external service (`include:` mechanisms) authorized to send email on behalf of the domain. |
| **TXT / DMARC** | Shows the domain's policy for failed email authentication (`none`, `quarantine`, `reject`) and where forensic/aggregate reports are sent. |
| **NS** | Identifies the authoritative DNS hosting provider. |
| **A / AAAA / CNAME** | Maps IPv4/IPv6 addresses and aliases pointing to cloud hosting and SaaS endpoints. |

### Certificate Transparency (CT) Logs
- **Mechanism:** Publicly trusted Certificate Authorities (CAs) must log every issued TLS/SSL certificate to public append-only logs.
- **Passive Enumeration:** Querying `crt.sh` (e.g., searching `%.target.is`) reveals all historical and active subdomains, internal hostnames, and staging environments—along with their first-seen dates—**without sending a single packet to the target**, avoiding the log noise generated by active DNS brute-forcing.

### Document Metadata & Tech Stack Fingerprinting
- **Unsanitized File Metadata:** Published documents routinely leak internal details:
  - **PDFs (`pdfinfo`, `exiftool`):** Author usernames, producing software/versions, and creation/modification timestamps.
  - **Office Files (`docProps/core.xml`, `app.xml`):** Last-modified-by usernames and internal company names.
  - **Code Repositories:** Git commit author names, email addresses, and timestamps.
- **Tech Stack Fingerprinting:** Passive inspection of normal web responses and public postings reveals backend technologies and outdated versions:
  - **HTTP Response Headers:** `Server`, `X-Powered-By`, and framework-specific session cookie names.
  - **HTML Source:** `<meta name="generator">` tags and asset directory paths (e.g., `/wp-content/`, `/static/js/`).
  - **Browser Extensions & Job Ads:** Tools like **Wappalyzer** identify frameworks and version numbers from passive page loads, while job listings (*"looking for an AWS specialist"*) directly confirm internal tooling.

---

## 5. Operational Security (OPSEC)
**Definition:** _OPSEC is the process of protecting individual pieces of data that, if aggregated by an adversary, could reveal your real-world identity, location, or investigative intent._

- **Reciprocal Surveillance:** Every web server logs visitor IP addresses, user agents, and `Referrer` headers. Sophisticated targets monitor their logs to detect who is investigating them and from where.

| OPSEC Layer | Risk | Mitigation & Discipline |
| :--- | :--- | :--- |
| **Environment Isolation** | Malware on target sites or persistent trackers/cookies linking research to your daily activity. | Conduct investigations inside a dedicated **Virtual Machine (VM)** or an amnesic live OS like **Tails OS** (which boots from USB and routes all traffic through Tor). Never use personal devices directly. |
| **Network & Location** | Home or institutional IP addresses directly identify the investigator in server logs. | Route traffic through a trusted **VPN**, **Tor**, or public networks (libraries, cafes). Note that VPNs and ISPs still see both endpoints even though the target cannot. |
| **Browser Fingerprinting** | Screen resolution, installed fonts, and user-agent strings uniquely identify a browser even without cookies. | Use a dedicated research browser never logged into personal accounts, enable script blockers, and avoid running the browser window fullscreen to mask native monitor resolution. |
| **Persona (Sock Puppets)** | Platforms like LinkedIn notify targets when an authenticated user views their profile. | Professionals use **sock puppets** (fake accounts with AI-generated photos, avoiding stock images that can be reverse-searched). Note: Sock puppets violate platform Terms of Service and are **prohibited** in passive-only academic labs. |
| **Behavioral OPSEC** | Human error defeats technical controls via cross-contamination. | Never log into personal accounts (Gmail, social media) inside the research VM, and exercise strict **copy/paste discipline** to avoid pasting personal URLs, notes, or passwords into research windows. |

---

## 6. Lab 6 Scope & Methodology
For the upcoming **Lab 6** assignment, reconnaissance and planning are strictly constrained to legal, passive boundaries:
- **Target & Objective:** Select an organization or company in Iceland, gather all available public intelligence, and formulate a hypothetical attack plan (without executing any attacks).
- **Rules of Engagement:** Strictly passive only—no active scanning/exploitation, no physical intrusion, no bribery, and **no fake accounts (sock puppets) or contact with staff**. Every step in the proposed attack plan must remain legal (at most touching a legal gray zone without committing a crime).
- **Documentation & Grading Requirements:**
  1. Explicitly attribute the exact OSINT method used for every finding (e.g., WHOIS, MX record, CT log, document metadata)—unattributed findings are not graded.
  2. Apply at least **three distinct OSINT methods**.
  3. Cite every source properly using a citation manager (such as **Zotero**) exported in **BibTeX** format.

---
Second half of lecture can be found here: [[Lecture 6/7: Computer Networks]]

---
*Wiki page was created with the help of generative AI.*  
*Raw lecture notes can be found here: [Lecture_6](https://github.com/viktoryngvi/KnowledgeBase2/blob/main/Raw_Lecture_Notes/Ragnar23_L6.txt)*