Further Studies

* How can you prevent wildcard injection attacks,
such as the one with rm shown in the slides?

* **The ”Curl | Bash” Problem**: Find a recent example
of a supply-chain attack where a remote script was
compromised. If you must install software this way,
what specific steps should you take to verify the
script’s integrity before running it?

* **Principle of Least Privilege**: Why is sudo safer
than logging in as root directly? Research the
concept of the ”Audit Trail” in system logs. How
does sudo help track who did what?

Experiments

**Path Hijacking:** Create a safe experiment on your
own machine (or in a VM): Create a script named ’ls’
in a local folder, modify your $PATH, and see if you
can trick your shell into running it. How do modern
OSs (Windows/Linux) try to prevent this by default?

**The Un-deletable File:** Create a file named ’-i’.
What happens if you try to delete it with rm -i. Why?
How do you fix it?

=============================================

A wildcard: is a special character that represents multiple filenames.
The most common ones are:
Wildcard	Meaning
*	Matches any number of characters
?	Matches one character
[abc]	Matches one character from the set
	

Rm * tells linux to delete every file in current directory that matches *.
A good way to prevent wildcard injection attack is to avoid letting user-controlled input be interpreted as a wildcard by the command line. 


Can use Quote user input: rm -- #$filename” 

This prevents wildcard characters inside the variable from being expanded by the shell. 

2. use -- , it tells many command-line programs that options have ended.

Rm – “$filename”: prevents a filename beginning with – from being interpreted as a command option. 

3. Validate user input. Check that the input is actually a valid filename and that it meets the requirements.
 
4. Avoid executing shell commands with user input. Can use Python’s built-in file operations rather than executing shell commands.
 
Wildcard injections and command injections are related, but not identical. Wildcard injection abuses filename expansions, while command injection allows an attacker to alter or execute commands.


Curl | Bash Problem: you downloaded a script from the internet and immediately executed it without checking what it contained or had been modified. 
Real example: Shai-Hulud 2.0 (November 2025), a supply-chain attack.

It targeted the npm ecosystem (JavaScript packages). Attackers compromised legitimate npm maintainer accounts and injected malicious code into hundreds of legitimate packages. 

The malware could:

•	Seach for sensitive information, including passwords, API keys and access tokens

•	Steal GitHub and cloud credential (AWS, Azure and Google Cloud)

•	Upload stolen information to attacker-controlled locations

•	Use stolen credentials to compromise additional packages and repositories

•	Delete files in certain circumstances if it could not achieve its other objectives

The attack demonstrated that trusting the name of a software package or its publisher is not enough. The software itself must also be verified.
How to verify a remote script before executing it: Suppose a software developer tells you to install a program using: curl -fsSL https://example.com/install.sh | bash

Instead, download the script without executing it: curl -fsSL [https://example.com/install.sh -o install.sh](https://example.com/install.sh%20-o%20install.sh)

This saves the script locally as install.sh

Then inspect the script using less install.sh. Look for suspicious behaviour such as:

•	Unexpected downloads from unfamiliar websites

•	 Commands that collect environment variables or credentials

•	Unexpected deletion of files

•	Commands that modify permissions or create new users

•	Obfuscated or encoded commands that hide what the script does

Can also do a checksum, it’s a digital fingerprint of a file: sha256sum install.sh, which produces a SHA-256 hash. Compare the result against the checksum published by the official software developer through a trusted, independent channel. If the hashes don’t match, DO NOT execute the script. 
Important: Downloading both the script and its checksum from the same compromised server is not sufficient. An attack could replace both.

**Principle of Least Privilege:** sudo is safer than logging in as root directly because every user should have only the permissions necessary to perform their tasks, and only for as long as those permissions are needed.

**Root: ** The administrator account in Linux. It has virtually unlimited control over the system.

**Sudo: ** Allows an ordinary user to execute specific commands with elevated privileges, usually as root. 

Audit Trail is a record of activities performed on a computer system. It helps system administrators investigate:

•	Who performed an action?

•	What command did they execute?

•	When did they execute it?

•	Did the action succeed or fail?