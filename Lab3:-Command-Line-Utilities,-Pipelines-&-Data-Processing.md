## Overview

This lab focused on solving a scavenger-hunt style challenge using command-line tools. The main objective was not the flags themselves, but learning how to:

- Process text efficiently
- Extract information from structured and unstructured data
- Chain commands together through pipelines
- Automate repetitive tasks
- Navigate file systems efficiently
- Apply the Unix Philosophy

The challenge was divided into three trails:

1. Text processing
2. JSON processing
3. Log analysis

---

# Pipelines

## What is a Pipeline?

A pipeline passes the output of one command directly to another command.

Example:

```bash
grep "ERROR" logfile.txt | sort | uniq
```

The `|` operator connects programs together.

Benefits:

- Efficient
- Readable
- Modular
- Easy to debug

---

# Text Processing

A large portion of command-line work involves reducing large amounts of text into useful information.

## grep

Used to filter lines matching a pattern.

Example uses:

- Find log entries
- Locate markers
- Search configuration files
- Search for keywords

Common concepts:

```bash
grep "ERROR" logfile
grep "^START"
grep "END$"
```

Regular expressions make grep extremely powerful.

---

## cut

Extracts specific fields or columns.

Example:

```bash
echo "user:1234" | cut -d':' -f2
```

Output:

```text
1234
```

Useful when data has consistent separators.

---

## tr

Transforms or deletes characters.

Examples:

```bash
tr 'a-z' 'A-Z'
tr -d '.'
```

Useful for:

- Cleaning data
- Formatting output
- Character replacement

---

## rev

Reverses text.

Example:

```bash
echo "hello" | rev
```

Output:

```text
olleh
```

Useful when information is intentionally obfuscated.

---

## head and tail

View the beginning or end of input.

Examples:

```bash
head -n 5 file.txt
tail -n 10 file.txt
```

Often used after filtering operations.

---

## sed

Stream editor used for modifying text streams.

Common tasks:

- Replace text
- Remove characters
- Reformat output

Example:

```bash
sed 's/error/warning/'
```

---

## awk

A powerful pattern-matching and data-processing language.

Useful for:

- Selecting fields
- Performing calculations
- Conditional filtering

Example:

```bash
awk '{print $2}'
```

Awk is often considered one of the most powerful command-line data analysis tools.

---

# Structured Data Processing

## JSON

JSON (JavaScript Object Notation) is a common format used for:

- APIs
- Configuration files
- Data exchange

Example:

```json
{
  "name": "alice",
  "role": "admin"
}
```

---

## jq

jq is the command-line equivalent of grep for JSON.

Instead of treating JSON as text, jq understands the structure.

Example:

```bash
jq '.name'
```

Benefits:

- Reliable parsing
- Supports filtering
- Supports transformations
- Supports queries across nested structures

Source: trail_script.sh 【2-0b8ca3】

---

# Log Analysis

Logs are one of the most important sources of information in cybersecurity.

Typical log analysis tasks include:

- Filtering specific event types
- Finding unusual activity
- Counting occurrences
- Identifying trends
- Investigating incidents

Source: lab3-scavenger_hunting.pdf 【1-02cf8f】

---

# Frequency Analysis

A common investigation technique is determining which value occurs most often.

Typical workflow:

```text
Extract data
→ Sort data
→ Count occurrences
→ Rank results
```

Tools often used:

```bash
sort
uniq -c
sort -rn
```

Applications:

- Most common IP address
- Most common username
- Most common error message
- Most common event type

Source: trail_script.sh 【2-0b8ca3】

---

# Hashing

The challenge used hashing to determine the next file in a trail.

## SHA-256

SHA-256 is a cryptographic hash function.

Properties:

- Deterministic
- One-way
- Sensitive to input changes

Even changing a single character produces a completely different hash.

Source: lab3-scavenger_hunting.pdf 【1-02cf8f】

---

## Why Newlines Matter

One of the most important lessons from the lab:

```bash
printf '%s'
```

and

```bash
echo
```

are not always equivalent.

Many versions of `echo` append a newline.

Since hashes are calculated on exact bytes:

```text
FLAG
```

and

```text
FLAG\n
```

produce different hashes.

Source: lab3-scavenger_hunting.pdf 【1-02cf8f】

---

# Automation

Your script demonstrates an important cybersecurity principle:

> If you repeat a process more than once, automate it.

Benefits:

- Faster execution
- Reduced human error
- Reproducible results
- Easier validation

Automation is heavily used in:

- Security operations
- Incident response
- Vulnerability management
- Digital forensics

Source: trail_script.sh 【2-0b8ca3】

---

# Data Types and Tool Selection

Different data formats require different tools.

| Data Type | Typical Tool |
|------------|------------|
| Plain Text | grep, sed, cut, awk |
| JSON | jq |
| Logs | grep, awk, sort, uniq |
| Filesystem | find |
| Cryptographic Data | sha256sum |

A key skill is selecting the right tool for the data format.

---

# Common Command-Line Investigation Workflow

1. Locate relevant files.
2. Filter useful information.
3. Extract required fields.
4. Clean or transform the data.
5. Aggregate results if necessary.
6. Verify findings.

Most command-line investigations follow some variation of this process.

---

# Security Relevance

Command-line skills are widely used in:

## Incident Response

- Reviewing logs
- Identifying suspicious events
- Tracking attacker activity

## Digital Forensics

- Recovering evidence
- Parsing artifacts
- Extracting indicators

## System Administration

- Configuration management
- Troubleshooting
- Monitoring

## Security Operations

- Threat hunting
- Log analysis
- Detection engineering

---

# Key Takeaways

- Small command-line tools become powerful when combined.
- Pipelines are a core feature of Unix-like systems.
- Different data formats require different tools.
- Structured data should be processed with structure-aware tools such as `jq`.
- Log analysis often focuses on filtering, counting, and correlation.
- Automation improves accuracy and efficiency.
- Cryptographic hashes are sensitive to even tiny input changes.
- Understanding data flow is often more important than memorizing commands.

---

# One-Sentence Summary

This lab demonstrated how complex problems can be solved by combining small command-line utilities to locate, filter, transform, analyze, and automate the processing of text, JSON, logs, and filesystem data.

---

**This summary was created with the assistance of a generative AI.**