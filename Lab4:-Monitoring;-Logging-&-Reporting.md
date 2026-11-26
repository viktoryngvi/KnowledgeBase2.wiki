## Overview

This lab focused on **File Integrity Monitoring (FIM)** using **AIDE (Advanced Intrusion Detection Environment)**.

The main objective was to detect:

- Files that were created
- Files that were deleted
- Files that were modified

Key lesson from the lab is that **file contents alone are not enough to determine whether a file has been altered from a security perspective.**

---

# File Integrity Monitoring (FIM)

## What is File Integrity Monitoring?

File Integrity Monitoring is the process of detecting unauthorized changes to files or directories.

Its purpose is to identify:

- Tampering
- Unauthorized modifications
- Unexpected file creation
- Unauthorized file deletion

---

# AIDE

## What is AIDE?

**AIDE (Advanced Intrusion Detection Environment)** is a Linux file integrity monitoring tool.

AIDE works by:

1. Creating a baseline of the filesystem.
2. Recording important file attributes.
3. Comparing future states against that baseline.
4. Reporting differences.

---

# Baselines

## What is a Baseline?

A baseline is a trusted reference state of a system.

Before any changes occur, AIDE records information such as:

- File permissions
- File owner
- File group
- File hashes

Future scans compare the current system against this baseline.

### Why is a Baseline Important?

Without a baseline, there is no way to know whether a file has:

- Changed
- Been deleted
- Been created

A monitoring system needs a known-good state for comparison.

---

# Cryptographic Hashes

## What is a Hash?

A cryptographic hash is a fixed-length value generated from data.

Properties:

- Same input = same hash
- Small changes produce different hashes
- Difficult to reverse

Example:

```text
File Content -> SHA-256 -> Hash Value
```

Hashes are often used to verify file integrity.

---

# Why Hashes Alone Are Not Enough

A major concept from the lab is:

> A content hash only detects content changes.

Consider:

```text
report.txt
Permissions: rw-r-----
```

An attacker changes permissions to:

```text
report.txt
Permissions: rwxrwxrwx
```

The contents remain identical.

Results:

- Hash unchanged
- File contents unchanged
- Security risk increased

A hash-only solution would miss this change.

---

# File Metadata

## Important Metadata

### Permissions

Permissions define:

- Who can read
- Who can write
- Who can execute

Security concern:

- Unauthorized access
- Privilege escalation

### Owner

Identifies the user who owns the file.

Security concern:

- Ownership modified to grant control to another account

### Group

Determines shared access among users.

Security concern:

- Sensitive files exposed to larger groups

### Hash

Represents file content integrity.

Security concern:

- Detects file tampering

---

# Types of Changes Detected

File integrity monitoring generally detects three categories of change.

## Created (Added)

A file exists now but did not exist in the baseline.

Examples:

- Malware dropped a payload
- Unauthorized file creation

---

## Deleted (Removed)

A file existed in the baseline but no longer exists.

Examples:

- Log removal
- Deletion of important system files

---

## Changed

A file still exists but differs from the baseline.

Examples:

- Content modified
- Permissions changed
- Owner changed
- Group changed

---

# Monitoring vs Logging

## Logging

Logging records events.

Examples:

- Login attempts
- Service starts
- File access events

Logging answers:

> "What happened?"

---

## Monitoring

Monitoring analyzes system activity and state.

Examples:

- Detecting modified files
- Detecting unusual login attempts
- Detecting suspicious activity

Monitoring answers:

> "Is something wrong?"

---

## Relationship Between Them

Logging generates data.

Monitoring uses that data to identify problems and security events.

---

# Security Benefits of File Integrity Monitoring

## Attack Detection

Can reveal unauthorized modifications.

Examples:

- Malware changes
- System tampering
- Configuration changes

---

## Incident Response

Helps investigators determine:

- What changed
- What was deleted
- What was created

---

## Forensics

Provides evidence after a security incident.

Investigators can reconstruct system events from integrity reports.

---

# Hashing vs File Integrity Monitoring

| Hashing | File Integrity Monitoring |
|----------|----------|
| Detects content changes | Detects content and metadata changes |
| Focuses on file contents | Focuses on overall file state |
| Usually manual comparison | Automated monitoring |
| Limited visibility | Comprehensive auditing |

---

# Incident Response Perspective

File Integrity Monitoring supports the following phases:

## Detection

Identifies:

- New files
- Deleted files
- Modified files

These may indicate system compromise.

---

## Why is SHA-256 alone insufficient for file auditing?

Because it only detects changes to file contents and cannot detect changes to permissions, ownership, or group membership.

---

## What is a baseline?

A trusted reference state used for future comparisons.

---

## What three categories of file changes are commonly monitored?

- Added (Created)
- Removed (Deleted)
- Changed

---

## What security principle is most closely associated with file integrity monitoring?

**Integrity**

---

## Why might an attacker change file permissions instead of file contents?

Changing permissions can grant access without modifying the file contents, potentially avoiding hash only detection methods.

---
**Notes were created with the assistance of generative AI.**