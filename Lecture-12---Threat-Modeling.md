## Threat Modelling
**What is it?**\
Threat Modelling is a structure way of thinking like an attacker during the design phase of a system to spot security flaws before anything is built or deployed.\

### Terminology
The terms that we need to keep in mind when performing threat modelling:\
* **Asset**: What are you protecting: the money, the account, the file the service being up.
* **Threat**: what could happen to it.
* **Adversary**: Who would do it. A threat with nobody behind it is an accident, not an attack.
* **Control**: What you do about it. Every habit on the hand-out is one.

**Every control does one of three jobs**:
1. It prevents
2. It notices
3. Or lets you recover afterwards.
Mostly only prevent - and control that only prevents tells you nothing when it fails.

### Worked Example: Automatic Updates
Here is an example from the lecture with the proposed suggestion:\
```
Turn on automatic updates
```
* **Protects against**: The bug somebody has already fixed, and whoever is scanning for the version you still run.
* **Does not**: What nobody has fixed yet, software nobody maintains, the machine nobody remembered - or an update that is itself the attack: it crosses a **trust boundary**, and what you trust is somebody else's build arriving unaltered.
* **Costs**: a reboot at the wrong moment, and a change nobody tested - which is why patching is a process, not a switch.
* **Who**: you, once. Then it is the owner's job; the machine with no owner stays unpatched.

---

## The activity

During the class we drew suggestions and we were supposed to present answers in this order:
1. What does it protect against - and from whom?
2. What does it **not** protect against?
3. What does it cost: money, time, convenience, somebody else's work?
4. Who has to do it - and what happens when they don't?

**Key vocabulary**: _Preventive_, _Detective_ and _Corrective_.
* What measure buys against what it costs
* A habit that protects against everything is one nobody has tested.

When answer the second question ```What does it **not** protect against?```\
We used the STRIDE model as a checklist:
* **S**poofing
* **T**ampering
* **R**epudiation
* **I**nformation disclosure
* **D**enial of service
* **E**levation of privilege

--- 

## Break Down of the STRIDE model

### 🎭 Spoofing (Identity Spoofing)
**Definition:** An attacker pretends to be someone or something else by falsifying data to gain unauthorized access or trust.

**Example:** 
- Forging email headers to impersonate a trusted sender
- Faking IP addresses to appear as a trusted network device
- Creating fake login pages to steal credentials

**Impact:** Loss of authentication, unauthorized access, identity theft

**Mitigation:**
- Strong authentication mechanisms (multi-factor authentication)
- Digital certificates and signatures
- Secure identity verification protocols
- Input validation and verification

---

### 🔧 Tampering (Unauthorized Modification)
**Definition:** An attacker modifies data or system components without authorization to alter behavior or compromise integrity.

**Example:**
- Modifying data in transit over an unencrypted network
- Altering application code or configuration files
- Changing database records to gain advantages
- Modifying system binaries or libraries

**Impact:** Data corruption, system malfunction, unauthorized privilege escalation

**Mitigation:**
- Encryption of data in transit and at rest
- Digital signatures and integrity checks (HMAC, checksums)
- Access controls and permission management
- Code signing and verification
- Secure configuration management

---

### 📝 Repudiation (Denial of Action)
**Definition:** An attacker denies having performed an action, claiming they didn't send a message or perform a transaction, with no way to prove otherwise.

**Example:**
- A user denies making a purchase after completing the transaction
- An administrator claims they didn't delete critical files
- Sending a message then denying it was sent

**Impact:** Accountability loss, legal disputes, inability to track malicious actions

**Mitigation:**
- Comprehensive audit logging and monitoring
- Digital signatures and non-repudiation mechanisms
- Tamper-proof logs with timestamps
- Secure authentication records
- Legal agreements and terms of service

---

### 🔓 Information Disclosure (Privacy Violation)
**Definition:** Sensitive information is exposed to unauthorized parties, compromising confidentiality.

**Example:**
- Exposing personal data through unsecured APIs
- Leaking credentials in error messages
- Storing sensitive data in plain text
- Inadequate access controls revealing sensitive files

**Impact:** Privacy breaches, compliance violations (GDPR), identity theft, competitive disadvantage

**Mitigation:**
- Encryption of sensitive data
- Strong access control and least privilege principle
- Secure configuration and secrets management
- Input/output validation
- Regular security audits and penetration testing
- Data minimization and proper data classification

---

### 🛑 Denial of Service (DoS)
**Definition:** An attacker prevents legitimate users from accessing services by overwhelming or disabling system resources.

**Example:**
- Flooding a server with traffic (DDoS attack)
- Consuming all available disk space
- Exhausting database connections
- Triggering resource-intensive operations repeatedly
- Network bandwidth saturation

**Impact:** Service unavailability, business interruption, reputation damage, financial loss

**Mitigation:**
- Rate limiting and traffic throttling
- Load balancing and redundancy
- Resource monitoring and auto-scaling
- Input validation to prevent resource exhaustion
- Network segmentation and DDoS protection services
- Disaster recovery and business continuity planning

---

### 🚀 Elevation of Privilege
**Definition:** An attacker gains higher-level permissions or access rights than initially granted, allowing unauthorized actions.

**Example:**
- Exploiting software vulnerabilities to gain admin access
- Leveraging unpatched systems to escalate privileges
- Abusing misconfigured permissions or sudo rules
- Using buffer overflow exploits to execute arbitrary code
- Social engineering to obtain admin credentials

**Impact:** Complete system compromise, unauthorized data access, malware installation, system sabotage

**Mitigation:**
- Principle of least privilege (grant minimum necessary permissions)
- Regular security updates and patch management
- Strong access control lists (ACLs)
- Secure coding practices
- Security training and awareness
- Vulnerability scanning and remediation
- Privilege management and monitoring tools

---

## STRIDE in Threat Modeling

STRIDE is commonly used during threat modeling exercises to systematically identify potential security threats in a system by asking:

- **For each component:** Could this element be spoofed, tampered with, have repudiation issues, disclose information, suffer DoS, or allow privilege escalation?

This structured approach helps security teams develop comprehensive threat awareness and implement appropriate security controls.

---

## References

- Microsoft Threat Modeling Tool documentation
- Security best practices and standards (NIST, OWASP)
- STRIDE framework - systematic threat identification methodology

