## Table of Contents
1. [Operating System Fundamentals](#1-operating-system-fundamentals)
2. [Core OS Functionalities](#2-core-os-functionalities)
3. [Common Operating Systems](#3-common-operating-systems)
4. [OS Security & Access Control](#4-os-security--access-control)
5. [Logging, Auditing & Integrity](#5-logging-auditing--integrity)
6. [Common Vulnerabilities & Exploits](#6-common-vulnerabilities--exploits)

---

## 1. Operating System Fundamentals
**Definition:** _An event-driven program that manages hardware state and acts as a bridge between user applications and physical hardware._

### Privilege Levels & Protection Rings
Hardware architectures (such as x86) enforce privilege separation using hardware rings to prevent user applications from directly accessing or damaging hardware and core system memory.

| Privilege Level | Mode Name | Capabilities & Restrictions |
| :--- | :--- | :--- |
| **Ring 0** | Kernel Mode | Full access to all hardware instructions; can manipulate memory mappings and disable interrupts. |
| **Ring 3** | User Mode | Restricted subset of instructions; applications run here and cannot directly access hardware or kernel memory. |

- **System Calls & Context Switching:** When a user-space program needs hardware access (e.g., reading a file or I/O), it triggers a system call. It attempts to hand control over to the OS, which switches to Kernel Mode to verify and execute the task. If a user process attempts an unauthorized privileged instruction, the CPU traps the violation and the OS typically terminates the process.

---

## 2. Core OS Functionalities

### Process & Memory Management
- **Program vs. Process:** A **program** is a set of static instructions stored on disk. A **process** is a program actively in execution, loaded into RAM with its own state, registers, and memory space.
- **Virtual Memory:** Memory must be shared among processes while remaining isolated. Each process sees a contiguous virtual memory address space that can be much larger than physical RAM. The OS maps virtual addresses to physical RAM addresses.
  - **Isolation:** Process A cannot access Process B's physical memory pages, nor can user processes access kernel memory.
  - **Segmentation Fault (Segfault):** Occurs when a process attempts to access a virtual memory address that has no valid mapping to physical memory.

### I/O & Interrupt Management
I/O operations are millions of times slower than CPU cycles. To avoid wasting CPU time via busy-waiting, the OS handles I/O asynchronously:
1. **Request:** The user program requests I/O via a system call.
2. **Sleep:** The OS places the process in a "Waiting" state and yields the CPU to other processes.
3. **Interrupt:** Once the hardware finishes the I/O operation, it sends an electrical interrupt signal to the CPU (or wakes via a timeout condition if nothing arrives).
4. **ISR & Wake:** The CPU pauses its current task, jumps to the Interrupt Service Routine (ISR), and the OS moves the original process back to the "Ready" queue.

### File Systems & Storage Abstraction
- **Physical View:** Hard drives consist of millions of generic blocks (sectors).
- **Logical View:** The OS abstracts these blocks into files, directories, and paths, mapping filenames to physical block addresses and managing metadata such as permissions.

---

## 3. Common Operating Systems

| Feature | Unix / Linux | macOS | Windows |
| :--- | :--- | :--- | :--- |
| **Architecture & Kernel** | Linux is a monolithic kernel; drivers run in kernel space (making buggy drivers a kernel exploit risk). Distros bundle the kernel with GNU tools and package managers. | Built on top of the open-source Darwin core (hybrid kernel), though the OS itself is proprietary. Certified UNIX. | Proprietary NT kernel architecture. |
| **Resource Philosophy** | "Everything is a file" — hardware, sockets, and data are accessed via file descriptors using standard read/write operations and modular piped tools. | Follows the UNIX "everything is a file" model via file descriptors. | Resources are treated as abstract Objects managed via Handles (access is checked at handle creation). |
| **Configuration Storage** | Plain text configuration files (e.g., `/etc/`). Easily searchable with standard tools like `grep`. | Primarily text files and property lists (`.plist`). | Centralized hierarchical binary database (**The Registry**). Vulnerable to corruption if power is lost mid-write; cannot be searched with standard path/grep tools. |

---

## 4. OS Security & Access Control

### Trusted Computing Base (TCB)
**Definition:** _All protection mechanisms within a computer system (hardware, firmware, and software) responsible for enforcing a security policy._

- **Gatekeeper Role:** The OS mediates access between **Subjects** (users, processes) and **Objects** (files, hardware).
- **Complete Mediation:** Every protected access (typically performed via system calls) must be verified without relying on cached permissions.
- **Principle of Least Privilege:** A process should only possess the absolute minimum privileges necessary to perform its function. This limits the "blast radius" if an application (such as a calculator) is compromised, preventing it from accessing sensitive data or drivers.

### Authentication
Authentication splits into two distinct phases:
1. **Identification:** Claiming an identity (e.g., providing a username).
2. **Verification:** Proving that identity (e.g., password, biometric, cryptographic key).

- **Secure Password Storage:** The OS never stores passwords in plain text. Instead, it stores a one-way cryptographic hash. During login, the OS hashes the user's input (`InputHash = Hash(UserInput)`) and compares it against the stored hash.

### Access Control & File Permissions
Once authenticated, the OS uses a User ID (UID) to enforce authorization models:

| Model / System | Mechanism | Security Implications |
| :--- | :--- | :--- |
| **DAC (Discretionary Access Control)** | The file owner decides permissions (e.g., Linux `chmod`). | If malware runs under a user's account, it inherits the ability to alter that user's file permissions. |
| **MAC (Mandatory Access Control)** | System-wide security policy dictates permissions; users cannot override it. | Even the `root` user is restricted by policy rules. |
| **Linux (POSIX + ACLs)** | Files belong to a user and a single group, with read, write, and execute bits (`755` / `rwxr-xr-x`). ACLs can be layered on top to assign specific user/group rights. | Simple baseline, though strict single-group ownership requires ACLs for granular multi-user sharing. |
| **Windows (ACL Model)** | Uses Access Control Lists natively with 14 distinct permission types (Full Control, Modify, Read & Execute, etc.) and heavy folder inheritance. | Very granular permission assignment out of the box with no simpler underlying mode. |

### Privilege Escalation Vectors in Permissions
- **SUID (Set User ID):** Allows a user to execute a binary with the permissions of the file's owner (e.g., `/usr/bin/passwd` runs temporarily as `root` so standard users can update `/etc/shadow`). If an SUID binary contains a bug, attackers can exploit it to spawn a root shell.
- **Misconfigured `sudo` Rules:** Granting `NOPASSWD` access to binaries that can spawn shells or execute commands (catalogued on **GTFOBins**) allows immediate privilege escalation:
  - Running `sudo find . -exec /bin/sh \; -quit` spawns a root shell.
  - Running `sudo vi` gives full root privileges during editing, whereas `visudo` safely performs editing in user space and only elevates privileges when writing the file.

---

## 5. Logging, Auditing & Integrity

| Mechanism | Scope & Function | Locations & Details |
| :--- | :--- | :--- |
| **System Logs** | High-level textual or binary records of events (failed logins, `sudo` usage, crashes, service outputs). Not everything is logged by default. | **Linux:** Text files in `/var/log/` and binary `systemd` journal.<br>**macOS:** Unified Log (binary) and `/var/log/`.<br>**Windows:** Event Viewer (`.evtx` binary files per channel). |
| **System Auditing** | Kernel-level tracking that hooks into system calls to record granular actions (e.g., tracking if a specific file was read or modified). | Resource-intensive (generates high log volume), but required for strict compliance standards like PCI-DSS and HIPAA. |
| **File Integrity Monitoring (FIM)** | Detects unauthorized modifications (such as attackers replacing system binaries with trojans) by calculating and monitoring cryptographic checksums of critical files. | Triggers an immediate alert if the hash of a protected binary changes. |

---

## 6. Common Vulnerabilities & Exploits

| Vulnerability / Threat | Mechanism & Flaw | Mitigation & Defense |
| :--- | :--- | :--- |
| **Buffer Overflow** | Stems from languages like C/C++ allowing direct memory manipulation without bounds checking. Writing past a fixed buffer on the stack overwrites the function's **Return Address**, redirecting CPU execution to attacker-supplied shellcode. | **Bounds Checking:** Validate all input sizes.<br>**ASLR:** Randomizes memory layout so addresses cannot be predicted.<br>**DEP / NX:** Marks stack memory as non-executable. |
| **Race Conditions (TOCTOU)** | Exploits the context-switching gap between **Time-of-Check** (OS verifies user can write to `tmp.txt`) and **Time-of-Use** (OS writes to the file). An attacker swaps `tmp.txt` with a symlink to a sensitive file (like `/etc/shadow`) during the gap. | Minimize or eliminate the gap between permission verification and resource operation (atomic operations). |
| **Command Injection** | Passing unsanitized user input directly into a system shell command (e.g., `rm $filename` receiving `file.txt; rm -rf /`), causing the shell to expand and execute unintended commands. | Sanitize inputs, wrap variables in double quotes (`"$input"`), and use double dashes (`rm --`) so filenames are not interpreted as command flags. |
| **Privilege Escalation** | An attacker gains wider rights than intended, typically **Vertical Escalation** (moving from a standard user account to `root`). | Enforce Principle of Least Privilege, audit SUID binaries, and restrict `sudo` permissions. |
| **Rootkits** | Persistent malware designed to hide its presence and maintain remote control (e.g., for botnets). It hooks into or sits before system calls to filter out malicious files and processes from tools like `ls` and `ps`. | Kernel integrity protections, secure boot, and external offline scanning. |
| **Zero-Day Vulnerabilities** | Flaws known to attackers before the vendor is aware, leaving zero days to patch. | **Defense in Depth:** Rely on layered security controls (firewalls, strict access control, least privilege, and network segmentation) to contain the breach. |
| **DMA (Direct Memory Access) Attacks** | Hardware-level attacks (e.g., Thunderspy via Thunderbolt) where a bus master reads/writes physical RAM directly, completely bypassing the CPU, kernel, OS permissions, and encryption. | OS-level controls cannot stop DMA attacks once physical access occurs; requires hardware-level IOMMU/DMA protection and disabling vulnerable ports. |

---
*Wiki page was created with the help of generative AI.*  
*Raw lecture notes can be found here: [Lecture_4](https://github.com/viktoryngvi/KnowledgeBase2/blob/main/Raw_Lecture_Notes/Ragnar23_L4.txt)*