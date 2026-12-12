Indexed Table with overview of all the terminology that we have noted and common attacks and their explanations, Vulnerabilities and technologies split by chapters.

## Table of Contents
| Chapter |
| :--- |
| [Introduction](#introduction) |
| [Virtualization](#virtualization) |
| [CLI](#cli) |
| [OS](#os) |
| [Cryptography](#cryptography) |
| [OSINT/OPSEC & Computer Networks](#osintopsec--computer-networks) |
| [Networks](#networks) |
| [Web Security](#web-security) |
| [AI Security](#ai-security) |
| [Binary Exploitation](#binary-exploitation) |
| [Defense](#defense) |
| [Threat Modelling](#threat-modelling) |
| [AI Agents](#ai-agents) |
| [Phishing](#phishing) |

---

## Introduction
### Concepts
| Term | Definition | Extra info | Link |
| --- | --- | --- | --- |
| Cybersecurity | Protecting Systems, networks, and information against unauthorized access, modification and disruption | Focuses on **confidentiality**, **integrity** and **availability** | [[Core concepts and defense]] |
| Attack surface | The digital/physical/human surfaces attackers can use to perform an attack |  | [[Core concepts and defense]] |
| Vulnerability | A weakness that could be exploited by a threat. | Examples: outdated software, weak passwords, buffer overflows. | [[Core concepts and defense]] |
| Malware Worm | Malware that spreads itself to other computers, often by networks by spreading viruses to their hosts. | CIA Triad, ticks all boxes (Confidentiality, Integrity, Availability) | |
| Trojan | A type of malware virus where the attacker tricks you into installing or running a program that disguises itself as a legitimate, useful or harmless program. Unlike the worm, the trojan does not self replicate, instead hope you open or download them first. | Never trust randomly downloaded software of the internet, anti-virus scanners can act as detection, mitigation include caution and red-flags like firewall being down or anti-virus being down. | |
| Ransomware | Attackers get in through phishing emails, stolen remote-access credentials, unpatched software to gain access to your data and encrypt your information. After encrypting your information, they will black-mail their target into giving payment in order to de-crypt your data back. | Follow the 3-2-1 backup rule (3 copies of data, 2 different media types, 1 storied offline) so the malware can't alter or encrypt your data. Never pay the attacker as there is no guarantee you will get access to your data afterwards. | |
| Persistence | Not a standalone category of malware like Trojan, but a core technique or behaviour that malware uses to survive reboot, logouts or basic cleanup attempts. | If malware only runs in a device's RAM, restarting a computer wipes it clean, attackers want the program to persist, so they abuse startup folders, cron jobs and other methods to ensure that if you restart your device the program will re-run and continue being active. | |
| Command and Control (C2) | Once a malware gets onto a machine and establishes persistence, it needs another way to talk back to the attacker to receive orders, download extra tools, send out stolen data.. C2 is a hidden "phone line" betwen the compromised computer and the attacker's server. | How it works: instead of the attacker constantly connecting into your computer (which firewalls usually block) the infected machine quietly reaches out to the attacker's server at regular intervals asking "do you have any new instructions for me?" **Defense** Firewalls and DNS blockers automatically cut off connections to known malicious IP addresses or newly registered suspicious domains. | |
| Cyber Defence | Acting in anticipation to oppose an attack through cyber and cognitive domains. | Three points to keep in mind **Anticipation**: identify vulnerabilities and monitor threat intelligence, **Cyber Domains**: Secure Technical infrastructure using threat-hunting, **Cognitive Domain**: Protect human decision-making from social engineering.| |
| **CIA TRIAD** | **Confidentialy**: Prevent unauthorized discoluse, **Integrity**: Prevent unauthorized modification or forgery. **Availability**: Keeping systems and data usable when needed. | Most attacks actually violate at least one of these, and the CIA is a simplified model, does not include authenticity, non-repudiation, accountability and privacy, STRIDE for example is more advanced. | |
| **CVE** Common Vulnerabilities and Exposures | A registry of publicly known vulnerabilities. | A high CVE score alone does not mean that you are impacted, this depends on what the vulnerability is and if you are actively using that system or version. | [L1](https://github.com/viktoryngvi/KnowledgeBase2/wiki/Lecture-1%3A--Introduction-to-Cyber-Security) |
| *CVSS* | Common vulnerability scoring system | Measures severity, typically 0-10. Severity is not the same as organizational risk. | [[Core concepts and defense]] | 

### Attacks
| Attack | Surface | Layer | Function | Principle | Breaks | Methodology |
| ----   | ----    | ----  | ----     | ----      | ----   | ---- |
| Morris Worm (1988) | UNIX network Services, weak passwords | Network, Host | **Prevent**: patching, access restrictions.<br>**Detect**: Monitoring | Least privilege (assumed network users were trustworthy), Defense in depth (allowed fingerd to use gets() for buffer overflow), **Cost**: Fixing the bugs (disabling sendmail) and replacing gets() was low cost, but fixing broader design required authentication on the internet HIGH COST. | **Confidentiality**: [Possible]<br> **Integrity**: [Yes]<br> **Availabiltiy**: [Yes, Major] | Exploited Sendmail, fingerd and weak passwords. |
| Melissa Worm (1999) | Email attachments, Word macros | Application, Human | **Prevent**: macro restrictions.<br>**Detect**: antivirus | Fail-safe defaults (Word automatically executed embedded VBA macros without warning) **Cost**: Microsoft had to redesign office's macro security high cost. | **Confidentiality**: [No]<br> **Integrity**: [Yes]<br> **Availabiltiy**: [Yes] | Stolen AOL account posted infected word document to newsgroup "alt.sex" - supposed to have pwd to adult websites, document had a macro virus, so when the document was opened the code copied the infected document into the default template and lowered the program's macro security settings. |
| Mirai Botnet (201& | Exposed IoT services, default credentials | Network, Host | **Prevent**: Changing credentials.<br>**Detect**: traffic monitoring | Least privilege, Fail-safe defaults **Cost**: needed unique per-device passwords, stronger ecnryption (SSH) and extra memory/CPU to support (Massive at scale) | **Confidentiality**: [Possible]<br> **Integrity**: [Yes]<br> **Availabiltiy**: [Yes, Major] | Telecommunication network was exploited, and attackers compromised valid user IDs and passwords. Resulted in 40 illegal transfers. |
| Operation Olympic Games (2009) | physical with a USB flash drive and human intelligence assets | Physical | **Prevent**: Require authorisation for I/O devices.<br>**Detect**: Antivirus to scan for fingerprints and altered files | Least privilege (trusting any I/O device blindly), Defense in depth (Vulnerability in a specific version of Siemens Step7 software), **Cost**: Owners would need to update their OS to not trust unauthorised I/O low cost, updating software Siemens Step7 and watching CVE/CVSS for vulnerabilities - Low to medium cost | **Confidentiality**: [No]<br> **Integrity**: [Yes]<br> **Availabiltiy**: [Yes] | Infected an internal network with a USB, uitilizing a Siemens Step7 software, worm altered the spinning speeds of centrifuges, making them break while looking like normal telemetry data. |
| Ukrainian Power Grid Hacks (2015) | spear-Phishing emails, stole credentails and used remote takeover with legitimate software | Application, Human | **Prevent**: Training humans for better phishing awareness and backups (3-2-1) method and MFA.<br>**Detect**: Antivirus scanners, phishtank.org, flagging emails. | Defense in depth, **Cost**: Training and awareness for employees - low cost, adding MFA - low to medium cost | **Confidentiality**: [Yes]<br> **Integrity**: [No]<br> **Availabiltiy**: [Yes] | Use spear-phishing emails to gain access to administrator accounts, used remote takeover software and employed a TDoS (telephony denial of service) and use KIllDisk wiper to erase operator computers. |
| WannaCry ransomware attack | ransomware cryptoworm, targeting Window OS and encrypting data. | Application, Human | **Prevent**: Patch, update OS, keep dangerous software offsite / offline.<br>**Detect**: Antivirus scanners. | **Cost**: Keep backups (3-2-1) medium cost, update OS weekly - Low cost | **Confidentiality**: [No]<br> **Integrity**: [No]<br> **Availabiltiy**: [Yes] | A stolen exploit that targeted Windows OS with a worm that would encrypt data and attackers employed ransomware through bitcoin. |



### Vulnerability
| Vulnerability | What is it | How is it exploited | Affect/CIA Impact | Fix |
| ---- | ---- | ---- | ---- | ---- |
| Weak passwords | Easily guessed credentials (winter2026) | Dictionary or brute-force attacks | Unauthorized access, C/I/A potentially impacted | Require strong passwords, MFA, rate limiting - slowing down attackers |
| Default credentials | Manufacturer-provided passwords unchanged (admin/admin) | Attackers trying known default credentials | device compromise; C/I/A | Unique credentials, disable unused accounts |
| Unpatched software | Software contains known security vulnerabilities | Attackers exploit publicly known weaknesses (OSINT) | depends on vulnerability, C/I/A potential | Apply security patches but be careful to read patch notes |
| Excessive permissions | Users or processes have unnecessary privileges | Compromised accounts abuse their permissions | Unauthorized access or modification, C/I/A | Least privilege, permission audits |

### Technology
| Technology | What is it for | How it works | Security issues | Mitigate or Not Mitigate |
| ---- | ---- | ---- | ---- | ---- |
| Antivirus | Detects and blocks malware | Signatures and behavioural analysis | Unknown malware, false negatives | Mitigates: Unauthorised network conenctions<br>Does not mitigate: All attacks through allowed traffic |

--- 

## Virtualization

### Concepts 
| Term | Definition | Extra info |
| --- | --- | --- |
| Virtualization | Technology that allows multiple virtual environments to to run on one physical machine | Uses a hypervisor to create an manage Virtual Machines (VMs) |
| Virtual Machine (VM) | Software-based computer that runs its own operating system | Isolated from the host and other VMs, subject to hypervisor security. | Isolated from the host and other VMs, subject to hypervisor security. |
| Host Machine | The physical machine that the hypervisor runs on | The "main" computer that runs virtual machines |
| Guest Machine | Same as virtual machine, isolated computer system that runs on the host | Has it's own virtual CPU, RAM, disk, network and OS |
| Orchestration | Automated management, provisioning, scaling and coordination of virtual machines and virtual infrastructure | Can do this across many hosts, example program for this: Kubernetes |
| Bare-Metal Hypervisor (Type 1) | Runs directly on a computer's physical hardware without an underlying operating system | Hypervisor communicates directly with the physical CPU, memory and storage **Good performance**, provides better isolation, host crashing does not mean guests crash. |
| Hosted Hypervisors (Type 2) | Installed just like any standard desktop program and relies on host operating system to manage hardware resources and device drivers | Easy to use, simple installation and configuration. **Performance overhead** every hardware request must pass through the host OS first, so performance is slower than Type 2. If the host crashes all guests also crash. |
| Full Virtualization | Virtualization technique where a hypervisor completely simulates the underlying physical hardware, allowing an unmodified guest operating system to run inside a virtual machine as if it were installed directly on a physical computer. | The hypervisor intercepts privilege instructions from the gues OS, such as requests to access the CPU, memory or storage and translates them onto the physical hardware |
| hardware-Assisted virtualization | Built in processor features (Intel VT-x and AMD-V) to let a hypervisor run virtual machines directly on the CPU without slow software based translation | **Good performance** Nearly all modern Type 1 and Type 2 hypervisors require hardware-assisted virtualization to be enabled in the computer's BIOS/UEFI to function. |
| Paravirtualization | Where the guest OS core (kernel) is intentionally modified to recognize that it is running inside a virtual machine | The VM is aware it is virtualized and communicates directly with the hypervisor |
| OS-Level virtualization (Containerization) | Shares the host OS kernel, but isolates appplications in "containers" | Has weaker security, all containers on a host talk to the same kernel, a kernel vulnerability exploited inside a container varries a higher risk of breaking out to the host compared to a hypervisor-isolated VM. |
| Emulation | Simulates the hardware and instruction set of a different system. Guest code translated on the fly to run on the host's native architecture | Allows software designed for one type of hardware to run on entirely different hardware, high performance overhead due to constant translation. |
| VM Image | Basically a single file (or set of files) that act as virtual hard drives - containing the guest operating system, it's boot files, installed software and configuration settings | Like we used during assignments (.VDI) or (.qcow) | 
| Disk Snapshop | Captures the state of a VM's virtual disk, changes after the snapshot are stored separately, does not preserve running applications or RAM | Example: You install malware, then revert to a clean disk snapshot, the disk returns to its earlier state, but the VM generally needs to boot again. |
| Memory Snapshot (Saved State) | Captures the VM's execution state, including RAM contents, CPU registers, execution of running processes, relevant virtual device state | Example: You pause a VM while a program is running, save its state, and later resume execution from that point. **Important** Restore is a rollback, **Not a backup**. |
| Container | A process on the host's kernel with specific (restricted) "view" of the world. | **Filesystem**: The image, a writable layer, mapped folders from the host.<br>**Network**: virtual network interfaces, IP addresses, ports<br>**Users**User and group id, process in the container might believe it is root.<br>**Control groups (groups)**: resources limits (CPU and memory) |
| Side-channel attack | An attack that extracts sensitive information by observing indirect effects of computation rather than directly accessing protected data. | Example: Timing, cache behaviour, power consumption. |
| Image Provenance | Information about where an image came from and how it was built | Helps establish its origin and build history |
| Image Signature | Cryptographic proof that an image was signed by a particular key or identity and has not changed since signing | Does not prove the image is safe |
| Version Pinning | Specifying an exact dependency or image version instead of automatically using the latest | Pinning by digest provides stringer immutability than a mutable tag |
| Vulnerability scanning | Analyzing images and dependencies for known vulnerabilities | Cannot reliably detect every known vulnerability or malicious modification |
| Software Supply Chain | The components, tools, dependencies, and processes used to develop and distribute software | A compromise anywhere in the chain may affect the final image |



### Attacks
| Attack | Surface | Layer | Function | Principle | Breaks | Methodology |
| ----   | ----    | ----  | ----     | ----      | ----   | ---- |
| CPU side-channel attacks | Shared CPU resources, caches, execution units | Hardware / CPU | **Preventive**: Microcode updates, OS mitigations, isolations | Isolation, Defence in depth | **Confidentiality** | Exploit observable CPU behaviour, such as cache timing, to infer sensitive information across security boundaries |

**Comparing Meltdown, Spectre and Downfall**
| Attack | Vulnerability / Methodology | What makes it different? | Mitigation |
| ---- | ---- | ---- | ---- |
| Meltdown (2018) | Transient execution can expose privileged memory through a cache side channel | Bypasses memory privilege boundaries, particularly user/kernel isolation | Kernel Page Table Isolation (KPTI), hardware fixes |
| Specter (2018) | Manipulates branch prediction to cause speculative access to sensitive data | Tricks a victim into transiently accessing data and leaking it through a side channel | speculation barriers, software hardening, CPU mitigations |
| Downfall (2023) | Gather data sampling (GDS) exposes stale data from CPU vector operations | exploits intel GATHER instructions to sample data across security boundaries | CPU microcode updates |


### Vulnerability
| Vulnerability | What is it | How is it exploited | Affect/CIA Impact | Fix |
| ---- | ---- | ---- | ---- | ---- |
| Vm/Container Escape | When a malicious actor can utilise an attack to escape the container and gain access to the host machine | Through CVE vulnerabilities like a leaked file descriptor allowing you to point to host directories | Cause harm to Host machine, can be all of CIA | update virtual machines/containers |
| Hypervisor vulnerabilities | Where one flaw in the shared layer affects every guest: example allowing a malicious guest to read and write arbitrary memory belonging to other VMs and privileged host control Dom0 | Exploiting weaknesses in paravirtualizations' grant copy mechanism which allows shared memory | Affect: full host compromise, C/I impacted can also be A. | Only by updating |
| Resource Exhaustion | Where one guest consumes all resources that should be shared | A guest can cause a memory leak in the hypervisor, which could lead to a DoS of the entire host | Affects Host and potential DoS, Availability of CIA. |
| Management Plane | The console already is the host | Attacker compromises the central management console which could lead to them owning the host | Affects C/I/A | software updates |
| Insecure Images and Templates | represents a supply-chain and "golden image" attack vector where vulnerabilities, hardcoded secrets or intentional backdoors are backed into the pre-configuration blueprints used to spin up new virtual machines | Attackers upload malicious container images or pre-built VM appliances, disguised as popular tools, such as nginx. | Attackers can read private keys, API tokens, database passwords or default vendor accounts. Confiendetiality. | Scan images inside CI/CD pipelines and registries before they can ever be deployed to production. |
| Downfall (On the CPU) | A CPU side-channel vulnerability affecting certain intel processors. It can expose sensitive information across security boundaries. | An attacker executing code locally uses specially crafted CPU instruction to infer leftover data from previously executed operations | Confidentiality: High impact. Sensitive information, including cyptographic keys, could be leaked. | Update Intel CPU microcode through firmware or operating system updates. | 
| LeftoverLocals (On the GPU) | A GPU Information disclosure vulnerability caused by insufficient clearing of local memory between GPU computations | An attacker runs a malicious GPU Kernel that reads leftover data from another application's GPU computations | **Confidentiality**: high potential impact, sensitive data can leak | Update affected GPU driver/firmware, enable vendor-supported memory isolation and restrict GPU sharing between untrusted workloads |
| Cross-VM memory deduplication (In the hypervisor) | a vulnerability where shared memory pages allow one VM to infer information about another VM's memory layout. | An attacker creates memory pages matching those in a neighbouring VM and measures memory-write timing differences to detect deduplication | **Confidentiality**: Leaks information about memory layout. | Disable memory deduplication across untrusted VMs. |
| Compromised Base Image | A container image cotnains malicious software or vulnerable components | An attacker publishes or compromises an image that developers subsequently use | **Confidentiality**, **Integrity** | Trusted sources, image verification, scanning |
| Dependency Poisoning | Malicious or compromised third-party packages are included in an image | Attackers compromise a package repository or publish malicious dependencies | **Confidentiality**, **Integrity**, (Possibly)**Authenticity** | Dependency pinning, verification, scanning |
| Image Tampering | An image is modified without authorization | An Attacker modifies image layers or replaces an image in a registry | **Confidentiality**(Possible), **Integrity**, **Availability** (possibly)| Cryptographic signatures, digest pinning |
| Compromised Build pipeline | An attacker gains control over the image-building process | Malicious instructions or dependencies are introduced during the build | **Confidentiality**, **Integrity**, **Availability**(Possible) |
| Outdated Components | An image contains software with known vulnerabilities | Attackers exploit vulnerable packages after deployment | C/I/A: depends on vulnerability | Vulnerability scanning, updates, rebuilding |


### Technology
| Technology | What is it for | How it works | Security issues | Mitigate or Not Mitigate |
| ---- | ---- | ---- | ---- | ---- |
| Hypervisor | Run multiple isolated VMs on one physical machine | Allocates virtual CPU, memory, storage and devices to each VM | VM escape, hypervisor vulnerabilities, shared-resource attacks, insecure snapshots | Mitigates: isolation between VMs<br>No mitigate: Malware inside VMs, all side-channel attacks or compromised hypervisors |
| Provenance | Establishes image origin ad build history | Records information about the source, builder, and build process | Provenance may be falsified if not authenticated | Mitigates: Helps detect unexpected origins or build processes, No: Guarantees of secure code. |
| Signatures | Verify image authenticity and integrity | Cryptographically signs an image digest | A compromised signing key can sign malicious images | Yes: Unauthorized modification after signing. No: Malicious content signed by a trusted party. |
| Version Pinning | Ensure predictable image or dependency versions | References specific version or immutable digests | Pinned versions may become outdated | **Yes**: unexpected changes from mutable versions **No**: existing vulnerabilities in pinned components |
| Vulnerability Scanning | identify known vulnerabilities | Compares image components against vulnerability databases | False negatives, uknown vulnerabilities, incomplete dependency visibility | **Yes**: Many known vulnerable packages. **No**: All zero-days or malicious code |


---

## CLI

### Concepts
| Term | Definition | Extra info | Link |
| --- | --- | --- | --- |

### Attacks
| Attack | Surface | Layer | Function | Principle | Breaks | Methodology |
| ----   | ----    | ----  | ----     | ----      | ----   | ---- |

### Vulnerability
| Vulnerability | What is it | How is it exploited | Affect/CIA Impact | Fix |
| ---- | ---- | ---- | ---- | ---- |

### Technology
| Technology | What is it for | How it works | Security issues | Mitigate or Not Mitigate |
| ---- | ---- | ---- | ---- | ---- |

---

## OS
### Concepts
| Term | Definition | Extra info | Link |
| --- | --- | --- | --- |

### Attacks
| Attack | Surface | Layer | Function | Principle | Breaks | Methodology |
| ----   | ----    | ----  | ----     | ----      | ----   | ---- |

### Vulnerability
| Vulnerability | What is it | How is it exploited | Affect/CIA Impact | Fix |
| ---- | ---- | ---- | ---- | ---- |

### Technology
| Technology | What is it for | How it works | Security issues | Mitigate or Not Mitigate |
| ---- | ---- | ---- | ---- | ---- |

---

## Cryptography
### Concepts
| Term | Definition | Extra info | Link |
| --- | --- | --- | --- |

### Attacks
| Attack | Surface | Layer | Function | Principle | Breaks | Methodology |
| ----   | ----    | ----  | ----     | ----      | ----   | ---- |

### Vulnerability
| Vulnerability | What is it | How is it exploited | Affect/CIA Impact | Fix |
| ---- | ---- | ---- | ---- | ---- |

### Technology
| Technology | What is it for | How it works | Security issues | Mitigate or Not Mitigate |
| ---- | ---- | ---- | ---- | ---- |

---

## OSINT/OPSEC & Computer Networks
### Concepts
| Term | Definition | Extra info | Link |
| --- | --- | --- | --- |

### Attacks
| Attack | Surface | Layer | Function | Principle | Breaks | Methodology |
| ----   | ----    | ----  | ----     | ----      | ----   | ---- |

### Vulnerability
| Vulnerability | What is it | How is it exploited | Affect/CIA Impact | Fix |
| ---- | ---- | ---- | ---- | ---- |

### Technology
| Technology | What is it for | How it works | Security issues | Mitigate or Not Mitigate |
| ---- | ---- | ---- | ---- | ---- |

---

## Networks
### Concepts
| Term | Definition | Extra info | Link |
| --- | --- | --- | --- |

### Attacks
| Attack | Surface | Layer | Function | Principle | Breaks | Methodology |
| ----   | ----    | ----  | ----     | ----      | ----   | ---- |

### Vulnerability
| Vulnerability | What is it | How is it exploited | Affect/CIA Impact | Fix |
| ---- | ---- | ---- | ---- | ---- |

### Technology
| Technology | What is it for | How it works | Security issues | Mitigate or Not Mitigate |
| ---- | ---- | ---- | ---- | ---- |

---

## Web Security
| Term | Definition | Extra info | Link |
| --- | --- | --- | --- |
| **Cross-site Request Forgery (CSRF)** | web security attack that tricks a user's browser into performing an unwanted action on a website where the user is already authenticated | | [L8 Web Security](https://github.com/viktoryngvi/KnowledgeBase2/wiki/L8---Web-Security) |
| **Server-Side Request Forgery (SSRF)** | SSRF is a vulnerability that allows an attacker to induce a server-side application to make a request to arbitrary resources chosen by the attacker | | [L8 Web Security](https://github.com/viktoryngvi/KnowledgeBase2/wiki/L8---Web-Security) |
| Insecure Deserialisation | Insecure Deserialisation occurs when an application deserialises untrusted data without verifying its integrity or contents. | | [L8 Web Security](https://github.com/viktoryngvi/KnowledgeBase2/wiki/L8---Web-Security) | 

### Attacks
| Attack | Surface | Layer | Function | Principle | Breaks | Methodology |
| ----   | ----    | ----  | ----     | ----      | ----   | ---- |

### Vulnerability
| Vulnerability | What is it | How is it exploited | Affect/CIA Impact | Fix |
| ---- | ---- | ---- | ---- | ---- |

### Technology
| Technology | What is it for | How it works | Security issues | Mitigate or Not Mitigate |
| ---- | ---- | ---- | ---- | ---- |

---

## AI Security
### Concepts
| Term | Definition | Extra info | Link |
| --- | --- | --- | --- |

### Attacks
| Attack | Surface | Layer | Function | Principle | Breaks | Methodology |
| ----   | ----    | ----  | ----     | ----      | ----   | ---- |

### Vulnerability
| Vulnerability | What is it | How is it exploited | Affect/CIA Impact | Fix |
| ---- | ---- | ---- | ---- | ---- |

### Technology
| Technology | What is it for | How it works | Security issues | Mitigate or Not Mitigate |
| ---- | ---- | ---- | ---- | ---- |

### Attacks
| Attack | Surface | Layer | Function | Principle | Breaks | Methodology |
| ----   | ----    | ----  | ----     | ----      | ----   | ---- |

### Vulnerability
| Vulnerability | What is it | How is it exploited | Affect/CIA Impact | Fix |
| ---- | ---- | ---- | ---- | ---- |

### Technology
| Technology | What is it for | How it works | Security issues | Mitigate or Not Mitigate |
| ---- | ---- | ---- | ---- | ---- |

---

## Binary Exploitation
### Concepts
| Term | Definition | Extra info | Link |
| --- | --- | --- | --- |

### Attacks
| Attack | Surface | Layer | Function | Principle | Breaks | Methodology |
| ----   | ----    | ----  | ----     | ----      | ----   | ---- |

### Vulnerability
| Vulnerability | What is it | How is it exploited | Affect/CIA Impact | Fix |
| ---- | ---- | ---- | ---- | ---- |

### Technology
| Technology | What is it for | How it works | Security issues | Mitigate or Not Mitigate |
| ---- | ---- | ---- | ---- | ---- |

---

## Defense
### Concepts
| Term | Definition | Extra info | Link |
| --- | --- | --- | --- |

### Attacks
| Attack | Surface | Layer | Function | Principle | Breaks | Methodology |
| ----   | ----    | ----  | ----     | ----      | ----   | ---- |

### Vulnerability
| Vulnerability | What is it | How is it exploited | Affect/CIA Impact | Fix |
| ---- | ---- | ---- | ---- | ---- |

### Technology
| Technology | What is it for | How it works | Security issues | Mitigate or Not Mitigate |
| ---- | ---- | ---- | ---- | ---- |

---

## Threat Modelling
### Concepts
| Term | Definition | Extra info | Link |
| --- | --- | --- | --- |

### Attacks
| Attack | Surface | Layer | Function | Principle | Breaks | Methodology |
| ----   | ----    | ----  | ----     | ----      | ----   | ---- |

### Vulnerability
| Vulnerability | What is it | How is it exploited | Affect/CIA Impact | Fix |
| ---- | ---- | ---- | ---- | ---- |

### Technology
| Technology | What is it for | How it works | Security issues | Mitigate or Not Mitigate |
| ---- | ---- | ---- | ---- | ---- |

---

## AI Agents
### Concepts
| Term | Definition | Extra info | Link |
| --- | --- | --- | --- |

### Attacks
| Attack | Surface | Layer | Function | Principle | Breaks | Methodology |
| ----   | ----    | ----  | ----     | ----      | ----   | ---- |

### Vulnerability
| Vulnerability | What is it | How is it exploited | Affect/CIA Impact | Fix |
| ---- | ---- | ---- | ---- | ---- |

### Technology
| Technology | What is it for | How it works | Security issues | Mitigate or Not Mitigate |
| ---- | ---- | ---- | ---- | ---- |

---

## Phishing
### Concepts
| Term | Definition | Extra info | Link |
| --- | --- | --- | --- |

### Attacks
| Attack | Surface | Layer | Function | Principle | Breaks | Methodology |
| ----   | ----    | ----  | ----     | ----      | ----   | ---- |

### Vulnerability
| Vulnerability | What is it | How is it exploited | Affect/CIA Impact | Fix |
| ---- | ---- | ---- | ---- | ---- |

### Technology
| Technology | What is it for | How it works | Security issues | Mitigate or Not Mitigate |
| ---- | ---- | ---- | ---- | ---- |