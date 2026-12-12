Indexed Table with overview of all the terminology that we have noted and common attacks and their explanations.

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
| Attack surface | The digital/physical/human surfaces attackers can use to perform an attack |  | [[Core concepts and defense]] |
| Malware Worm | Malware that spreads itself to other computers, often by networks by spreading viruses to their hosts. | CIA Triad, ticks all boxes (Confidentiality, Integrity, Availability) | |
| Creeper (ARPANET worm) | Considered first worm malware, used PDP-10 system on the TENEX OS, moved through ARPANEt network and spread through connected devices | | | 
| Trojan | A type of malware virus where the attacker tricks you into installing or running a program that disguises itself as a legitimate, useful or harmless program. Unlike the worm, the trojan does not self replicate, instead hope you open or download them first. | Never trust randomly downloaded software of the internet, anti-virus scanners can act as detection, mitigation include caution and red-flags like firewall being down or anti-virus being down. | |
| Ransomware | Attackers get in through phishing emails, stolen remote-access credentials, unpatched software to gain access to your data and encrypt your information. After encrypting your information, they will black-mail their target into giving payment in order to de-crypt your data back. | Follow the 3-2-1 backup rule (3 copies of data, 2 different media types, 1 storied offline) so the malware can't alter or encrypt your data. Never pay the attacker as there is no guarantee you will get access to your data afterwards. | |
| Persistence | Not a standalone category of malware like Trojan, but a core technique or behaviour that malware uses to survive reboot, logouts or basic cleanup attempts. | If malware only runs in a device's RAM, restarting a computer wipes it clean, attackers want the program to persist, so they abuse startup folders, cron jobs and other methods to ensure that if you restart your device the program will re-run and continue being active. | |
| Command and Control (C2) | Once a malware gets onto a machine and establishes persistence, it needs another way to talk back to the attacker to receive orders, download extra tools, send out stolen data.. C2 is a hidden "phone line" betwen the compromised computer and the attacker's server. | How it works: instead of the attacker constantly connecting into your computer (which firewalls usually block) the infected machine quietly reaches out to the attacker's server at regular intervals asking "do you have any new instructions for me?" **Defense** Firewalls and DNS blockers automatically cut off connections to known malicious IP addresses or newly registered suspicious domains. | |
| Cyber Defence | Acting in anticipation to oppose an attack through cyber and cognitive domains. | Three points to keep in mind **Anticipation**: identify vulnerabilities and monitor threat intelligence, **Cyber Domains**: Secure Technical infrastructure using threat-hunting, **Cognitive Domain**: Protect human decision-making from social engineering.| |
| **CIA TRIAD** | **Confidentialy**: Prevent unauthorized discoluse, **Integrity**: Prevent unauthorized modification or forgery. **Availability**: Keeping systems and data usable when needed. | Most attacks actually violate at least one of these, and the CIA is a simplified model, does not include authenticity, non-repudiation, accountability and privacy, STRIDE for example is more advanced. | |
| **CVE** Common Vulnerabilities and Exposures | A registry of publicly known vulnerabilities. | A high CVE score alone does not mean that you are impacted, this depends on what the vulnerability is and if you are actively using that system or version. | [L1](https://github.com/viktoryngvi/KnowledgeBase2/wiki/Lecture-1%3A--Introduction-to-Cyber-Security) | 

### Attacks
| Attack name | Goal | vector/surface | What was interacted with | CIA property | detection | prevention |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- |

--- 

## Virtualization 
| Term | Definition | Extra info | Link |
| --- | --- | --- | --- |

---

## CLI
| Term | Definition | Extra info | Link |
| --- | --- | --- | --- |

---

## OS
| Term | Definition | Extra info | Link |
| --- | --- | --- | --- |

---

## Cryptography
| Term | Definition | Extra info | Link |
| --- | --- | --- | --- |

---

## OSINT/OPSEC & Computer Networks
| Term | Definition | Extra info | Link |
| --- | --- | --- | --- |

---

## Networks
| Term | Definition | Extra info | Link |
| --- | --- | --- | --- |

---

## Web Security
| Term | Definition | Extra info | Link |
| --- | --- | --- | --- |
| **Cross-site Request Forgery (CSRF)** | web security attack that tricks a user's browser into performing an unwanted action on a website where the user is already authenticated | | [L8 Web Security](https://github.com/viktoryngvi/KnowledgeBase2/wiki/L8---Web-Security) |
| **Server-Side Request Forgery (SSRF)** | SSRF is a vulnerability that allows an attacker to induce a server-side application to make a request to arbitrary resources chosen by the attacker | | [L8 Web Security](https://github.com/viktoryngvi/KnowledgeBase2/wiki/L8---Web-Security) |
| Insecure Deserialisation | Insecure Deserialisation occurs when an application deserialises untrusted data without verifying its integrity or contents. | | [L8 Web Security](https://github.com/viktoryngvi/KnowledgeBase2/wiki/L8---Web-Security) | 

---

## AI Security
| Term | Definition | Extra info | Link |
| --- | --- | --- | --- |

---

## Binary Exploitation
| Term | Definition | Extra info | Link |
| --- | --- | --- | --- |

---

## Defense
| Term | Definition | Extra info | Link |
| --- | --- | --- | --- |

---

## Threat Modelling
| Term | Definition | Extra info | Link |
| --- | --- | --- | --- |

---

## AI Agents
| Term | Definition | Extra info | Link |
| --- | --- | --- | --- |

---

## Phishing
| Term | Definition | Extra info | Link |
| --- | --- | --- | --- |