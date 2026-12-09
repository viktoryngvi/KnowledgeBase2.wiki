1. A company decides that the cost of upgrading a legacy server is too high compared to the value of the data it holds. They decide to leave it as-is and monitor it. Which Risk Management strategy is this?
```text
Risk Acceptance
```

2. The nightly backup job connects to the production database with an account that can read and change every table, although all it does is copy one of them. Which security principle does this violate?
```text
Least Privilege
```

3. A company's account provisioning gives every new employee an empty account, and each share they need is granted afterwards by their manager. Which principle is being applied?
```text
Fail-Safe Defaults
```

4. A file-integrity monitor reports that a system binary was modified at 03:00 by an account nobody recognises as active. What functional type of control is this?
```text
Detective
```

5. A password-reset form puts the new password into the URL, so it is written into the web server's access log, and the application then stores it in the database as plain text. Which layers of defence have failed? (Select all that apply)
```text
Data Security
Application Security
```

6. An attacker has dumped your user table, and the passwords in it were stored with a deliberately slow hash such as Argon2id. The database is already lost --- so what does the slow hash still buy you?
```text
Time: cracking is slow, and those days are the window to force resets
```

7. Which of the following are legally binding EU law, rather than voluntary frameworks? (Select all that apply)
```text
GDPR
CRA (Cyber Resilience Act)
NIS2 Directive
```
8. An intruder got into a server. Which arrangement leaves the logs usable as evidence?
```text
Shipped off the host as written, append-only, out of that admin's reach
```

9. A business determines that in the event of a database crash, they cannot afford to lose more than 15 minutes of data transactions. This metric is known as the:
```text
RPO (Recovery Point Objective)
```

10. Why is the "Castle and Moat" perimeter model considered outdated in favor of "Zero Trust"?
```text
Cloud and remote work leave no clear inside of the network.
```