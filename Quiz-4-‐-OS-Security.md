1. Which of the following best describes the "Trusted Computing Base" (TCB)?

   Answer: The hardware, firmware and software the guarantees rest on.

2. What is the primary architectural difference between the Kernel and User Space?

   Answer: The Kernel runs in Ring 0 with full hardware access; User Space is restricted.

3. Which of these produce the audit record, by enabling auditing or generating the evidence, rather than only reading it? (Select all that apply)

   A stored hash of /bin/login, compared so a Trojan raises an alarm
   The Linux audit daemon, with rules that watch /etc/shadow

4. A "Race Condition" (specifically TOCTOU) exploits which specific aspect of an Operating System?

   Answer: The gap between the permission check and the use, which a context switch can fill.

5. If a binary file /usr/bin/program has the SUID bit set and is owned by root, what happens when a standard user executes it?

   Answer: The program runs as root, the file's owner, until the process exits.

6. Why is the SUID bit a dangerous attack vector for Privilege Escalation? (Select all that apply)
   find / -perm -4000 lists them, an attacker's shortlist of entry points.
   A bug in the SUID binary, like a buffer overflow, yields a root shell.

7. Which of the following are true of Mandatory Access Control? (Select all that apply)
   A web-server process cannot read /home even as root.
   A system policy decides, and a user cannot override it.
   SELinux and the mobile operating systems implement it.

8. Files, devices and sockets all pass the same permission check on Linux. Why is one check enough for all three?

   Answer: All three are reached as file descriptors, so one interface governs them.

9. sudo -l shows

   (root) NOPASSWD: /usr/bin/find

   for an ordinary account. Why does one permitted program amount to root?

   Answer: It runs as uid 0, and its own arguments start a shell that stays uid 0.

10. 30 3 * * * root /usr/local/bin/backup.sh

      runs the script as root in /etc/crontab. The line pasted into a user's own crontab does not. Why?

      Answer: A user's table has no user field: root is the command's first word.