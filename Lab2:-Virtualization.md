## Overview

This lab introduced three foundational cybersecurity concepts:

1. Virtualization
2. Memory Forensics
3. Public Key Authentication (SSH)

The lab demonstrated how virtual machines provide isolated environments for experimentation and how sensitive information can exist in memory even when it is not accessible on disk.

---

# Virtualization

## What is Virtualization?

Virtualization allows a computer to run multiple independent operating systems on the same physical hardware.

Each virtual machine (VM):

- Has its own operating system
- Has its own memory
- Has its own virtual storage
- Behaves like a separate computer

Applications inside a VM generally do not affect the host system directly.

---

# Why Virtualization is Important

Virtualization is heavily used in cybersecurity.

Benefits include:

- Safe malware analysis
- Security testing
- System administration training
- Digital forensics
- Isolation from the host operating system

Instead of experimenting on a production system, security professionals perform testing inside isolated environments.

---

# Isolation

## What is Isolation?

Isolation means separating one environment from another.

Virtual machines create boundaries between:

- Host operating system
- Guest operating system

This reduces risk when working with:

- Malware
- Untrusted programs
- Security tools
- Experimental configurations

A key security principle is:

> Never perform dangerous testing directly on critical systems.

---

# Hypervisors

## What is a Hypervisor?

A hypervisor is software that creates and manages virtual machines.

Examples mentioned in the lab include:

- VirtualBox
- VMware
- Hyper-V
- QEMU
- UTM

---

# Virtual Machine Storage

Virtual machines store data in virtual disk images.

Examples:

- VDI (VirtualBox)
- VMDK (VMware)
- QCOW2 (QEMU)

A disk image represents an entire virtual hard drive inside a single file.

---

# Memory Forensics

## What is Memory Forensics?

Memory forensics is the analysis of a computer's RAM (Random Access Memory).

Rather than examining files on disk, investigators examine the system's active memory state.

This can reveal:

- Running processes
- Passwords
- Network connections
- Encryption keys
- Malware artifacts
- Sensitive information no longer stored on disk

---

# Why Memory Matters

Many people assume that if data is deleted from disk it is gone.

This is not always true.

A program may:

1. Load information into memory.
2. Delete the original file.
3. Continue running with the information stored in RAM.

As long as the process remains active, the information may still exist in memory.

_This is one of the central lessons of the lab._

---

# Live Data vs Persistent Data

## Persistent Data

Persistent data remains after shutdown.

Examples:

- Files
- Databases
- Configuration files

Stored on:

- SSDs
- Hard drives
- Virtual disks

---

## Volatile Data

Volatile data disappears when power is removed.

Examples:

- RAM contents
- Running processes
- Active sessions

Volatile data is often highly valuable during investigations because it contains the current state of the system.

---

# Memory Acquisition

## What is Memory Acquisition?

Memory acquisition is the process of capturing the contents of RAM for analysis.

The resulting dump is called a:

- Memory image
- Memory dump

Investigators can later analyze the memory image to search for evidence.

---

# Why Memory Forensics is Useful

Memory analysis can reveal information that may not exist elsewhere.

Examples include:

- Running malware
- Injected code
- Active user sessions
- Decrypted data
- Command history
- Network activity

Forensic investigators often prioritize memory collection before shutting a system down because volatile evidence may otherwise disappear.

---

# Digital Forensics Concepts

## Volatility

Volatility refers to how quickly data disappears.

RAM is highly volatile.

Hard drives are much less volatile.

The more volatile the evidence, the sooner it should be collected.

---

## Evidence Preservation

A major goal of digital forensics is preserving evidence.

Investigators attempt to:

- Minimize changes to systems
- Record acquisition methods
- Maintain evidence integrity

Proper evidence handling improves trustworthiness of forensic results.

---

# Authentication

## What is Authentication?

Authentication is the process of proving identity.

Common authentication factors include:

### Something You Know

Examples:

- Passwords
- PIN codes

### Something You Have

Examples:

- Security tokens
- Smart cards
- Private cryptographic keys

### Something You Are

Examples:

- Fingerprints
- Facial recognition

---

# SSH

## What is SSH?

SSH (Secure Shell) is a protocol used for secure remote access.

It provides:

- Encrypted communication
- Remote login
- Secure file transfer
- Administrative access

SSH is widely used in Linux and cybersecurity environments.

---

# Public Key Cryptography

SSH commonly uses public key cryptography.

A user generates:

- A private key
- A public key

The keys are mathematically related.

---

# Private Key

The private key is secret.

Characteristics:

- Never shared
- Stored securely
- Used to prove identity

If a private key is compromised, it should be replaced immediately.

---

# Public Key

The public key is meant to be shared.

Characteristics:

- Distributed freely
- Installed on servers
- Used to verify ownership of the matching private key

Knowledge of a public key alone does not grant access.

---

# Why SSH Keys Are Preferred

Compared to passwords, SSH keys provide:

- Stronger authentication
- Resistance to brute force attacks
- Better automation support
- No need to transmit a password

Organizations often disable password authentication entirely and require SSH keys.

---

# Jump Hosts

## What is a Jump Host?

A jump host is an intermediary system used to access other environments securely.

Purposes include:

- Centralized access control
- Monitoring
- Auditing
- Reduced attack surface

The lab's shared server was an example of a jump host.

---

# Security Principles Demonstrated

## Principle of Least Privilege

The lab intentionally restricted user privileges.

A user account could log in but could not directly access the protected information.

This demonstrates limiting permissions to only what is necessary.

---

## Defense in Depth

Multiple layers of protection were present:

- Virtualization
- User permissions
- Process isolation
- SSH authentication

Modern security relies on multiple protections rather than a single mechanism.

---

## Isolation

Virtual machines help contain risk and prevent accidental damage to host systems.

---

# Cybersecurity Applications

Virtualization and memory analysis are commonly used in:

## Malware Analysis

Run suspicious software safely.

## Incident Response

Investigate compromised systems.

## Threat Hunting

Identify malicious activity.

## Digital Forensics

Collect and analyze evidence.

## Research and Training

Build safe practice environments.

---

# Key Takeaways

- Virtualization creates isolated environments for safe testing.
- Hypervisors manage virtual machines.
- RAM contains valuable forensic evidence.
- Deleted files do not guarantee that information has disappeared.
- Memory forensics analyzes volatile system data.
- Evidence in memory may be recoverable even when inaccessible through normal system use.
- Authentication proves identity.
- SSH uses encrypted communication for secure remote access.
- Public and private keys serve different purposes.
- Private keys must never be shared.
- SSH keys are generally more secure than passwords.
- Jump hosts help centralize and secure administrative access.

---

# One-Sentence Summary

This lab introduced virtualization, memory forensics, and SSH key authentication, demonstrating how isolated environments improve security, how valuable evidence can persist in RAM, and how public key cryptography provides secure remote access.

---

**This summary was created with the assistance of a generative AI***.
