```
Zero Trust (”never trust, always verify”) sounds fine in
theory; this lecture only told you who is asking.
```

## Ward & Beyer, BeyondCorp: A New Approach to Enterprise Security
Every company today uses firewalls to enforce perimiter security. However, this security model is problematic because, when that perimeter is breached, an attacker has relatively easy access to a company's privileged intranet. As companies adopt mobile and cloud technologies, the perimeter is becoming increasingly difficult to enforce.\
Google is taking a different approach to network security.\
They are removing the requirement for a privileged intranet and moving their corporate applications to the internet.

## **What makes it trust a device?** The slide covered the user; the paper decides about machines too, on what evidence?
The BeyondCorp paper uses multiple evidence sources to determine device trustworthiness:

**Key Trust Indicators:**
* **Device Inventory & Procurement** - Only "managed devices" procured and actively managed by the enterprise are trusted
* **Device Certificates** - Devices must have certificates stored in a Trusted Platform Module (TPM) or secure certificate store
* **Device Qualification** - Devices are validated to ensure their certificate storage is sufficiently secure
* **OS Patch Level** - Devices with recent security patches receive higher trust tiers; unpatched devices get reduced access
* **Device Type/Class** - Specific models of phones, tablets, or other hardware get assigned particular trust levels
* **User Location** - Access from new or unexpected locations triggers re evaluation
* **Multiple Data Sources** - Google monitors 15+ sources ingesting 30-100 device state changes per second
* **Certificate Renewal** - Security checks are enforced periodically when certificates are renewed

**Dynamic Trust Assessment**:\
Rather than static trust, BeyondCorp uses a Trust Inferer that:
* Continuously monitors device state changes
* Dynamically assigns trust tiers based on current evidence
* Adjusts access levels (users accessing sensitive data get shorter-lived credentials)
* Can even deny access for devices with known vulnerabilities (like Stagefright)
* This is fundamentally different from traditional perimeter security—trust is per device, per-user, continuous, and evidence-based rather than binary (inside/outside the firewall).


## **Which principle does the proxy embody, and what principle does it violate?** (Hint: the Core Design Principles.)

### Which Principle Does the Proxy Embody?
The Access Proxy in BeyondCorp embodies the principle of "Complete Mediation":\
**Complete Mediation**: Every access request must be checked against security policy every time it passes through the system The proxy acts as a gatekeeper that validates every access attempt, examining:
* User identity
* Device trust level
* Current authorization status
* Application being accessed
* Risk context
* This ensures that no access bypasses the authorization check—even if a user was previously allowed, their status is verified on every request.

### The proxy potentially violates the principle of "Open Design" (or "Open Design Security"**):

**Open Design**: Security should not depend on the secrecy of the system design; it must remain secure even if attackers know exactly how it works\
Why the violation?

In traditional perimeter security, the proxy becomes a single point of failure and a high-value target for attackers\
If attackers compromise the proxy's design or location, they may:
* Create a choke point for lateral attacks
* Potentially bypass controls if the proxy's implementation is vulnerable
* Become a bottleneck in security
* BeyondCorp's solution: 
  * By shifting from network-based proxies to distributed, evice-centric authentication, it achieves both principles—maintaining complete mediation while removing the trust dependency on a centralized choke point.

## **What new single point of failure does this create** — and how does it affect incident response and recovery?

### The Problem:
The Device Inventory Service is the central repository that:

* Collects ~3 million data points per day (80TB) from 15+ sources
* Maintains the authoritative record of device state (OS patches, certificates, security agent status, ownership)
* Feeds the Trust Inferer, which assigns trust tiers
* Drives the Access Control Engine, which makes access decisions
* If this service fails, the entire authorization system collapses.

### Impact on Incident Response & Recovery:
**Cascading Failures:**
* **Data inconsistency**: Stale device inventory = wrong trust assignments
* **Access lockout**: Devices incorrectly downgraded lose access to critical resources
* **Lateral movement prevention**: Can't distinguish trusted from untrusted devices
* **Policy gaps**: Missing or corrupted inventory data prevents proper access decisions

**Operational Risks:**\

* Transposed or missing device identifiers → valid devices locked out
* Failed Active Directory syncs → stale user/group data → wrong access decisions
* Timing issues → devices provisioned correctly but not yet registered → no access until inventory catches up
* Exceptions management → manual overrides for zero-day patches create audit complexity
