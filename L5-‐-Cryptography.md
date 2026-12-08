Further Studies

•	The eMudhra keys were valid for about eighteen months before anyone noticed. What check would have caught a one-byte private key at issuance, and why does no authority appear to run it?

•	Why is a password manager’s master password not subject to the work-factor argument in the same way?


•	Post-quantum key exchange: which rows of the table above are actually threatened, and which are not?
•	What stops an attacker who records today’s traffic from reading it after stealing the server’s key next year?

=========================================================

The are two checks that could have been made.

**A.	Private key strength validation.**

The CA should verify that the generated private key has sufficient randomness and falls within the valid cryptographic range. For example, eMudhra used ECDSA P-384:

•	A P-384 private key should be an unpredictable value within a very large mathematical range

•	The affected keys had values such as 4, 56 and 237

•	These values are extremely small and be guessed almost instantly

A simple validation check would have rejected these keys before certification.


**B.	Compare the original and certified public keys.**

The CA should also compare:

•	The public key belonging to the original key pair generated inside the HSM

•	The public key that was actually included in the certificate

If they don’t match, something went wrong during key generation or transfer. Either of those checks would have caught the problem.

**Why it wasn’t caught?**Several reasons:

•	No mandatory requirement to check the private-key-strength for CA keys

•	Audits had a gap: eMudhra passed two independent audit cycles, but those audits did not test whether the generated private keys actually had sufficient cryptographic strength

•	Trust in the process: the keys were generated using certified Hardware Security Modules. This created confidence in the key-generation process, but the subsequent transfer procedure introduced the vulnerability.

Having a certified hardware does NOT guarantee that every operation performed with that hardware is secure.


**Work factor argument:** the amount of computational effort required to guess a password or crack a cryptographic key. A weak password could take seconds to guess, strong password might take millions of years to guess and a computationally expensive password hash makes every guessing attempt slower. The idea is to make brute-force attacks be impractical.

But a password manager’s master password is different, it uses a process called key derivation. When entering master password, the password manager runs it through a deliberatively expensive algorithm, such as Argon2id or PBKDF2m, making each password guess computationally expensive.


The problem with the eMudhra incident was that some private keys contained extremely small values, making them easy to guess.

•	A cryptographic key is generally expected to have sufficient randomness from the beginning

•	A password manager, however, expects humans to choose passwords, which are often less random


It compensates using:

•	Salt: prevents attackers from reusing precomputed password attacks across users

•	Key derivation: Makes each guess computationally expensive

•	Strong master passwords: increase the number of possible guesses


**Cryptographic private key**		        **Password manager master password**
Should have high randomness		          often human-generated
Weak keys can be guessed directly		  Guessing is deliberately slowed down
Relies heavily on secure key generation	          Relies on key derivation and password strength


Main idea behind post-quantum cryptography, PQS, is that some of the cryptographic algorithms we trust today could become breakable when sufficiently powerful quantum computer exist. But all cryptography is equally threatened.

2 important quantum algorithms to understand: Shor and Grover’s algorithm

Shor’s algorithm: Biggest threat today to public-key cryptography. It can efficiently solve mathematical problems that traditional computers struggle with, particularly:

•	Integer factorization

•	Discrete logarithms

Grover’s algorithm: a theoretical speedup when searching through possible solutions. It can brute-force attacks against symmetric encryption more efficient, but does not break it in same way Shor breaks public-key cryptography.


Protection is called Forward Secrecy, FS, or Perfect Forward Secrecy, PFS.

You connect to a bank using HTTPS without FS:

1.	Your computer and the bank establish an encrypted connection

2.	An attacker secretly records all the encrypted traffic

3.	One year later, the attacker steals the bank’s private key

4.	The attacker uses that key to decrypt the traffic recorded last year


FS can prevent this because Modern TLS can use ephemeral Diffie-Hellman key exchange, DHE or ECDHE. Instead of using the server’s long term private key to establish the session encryption key:

1.	Your computer and the server independently generate temporary key-exchange values

2.	They exchange public values

3.	Both independently calculate the same shared secret

4.	That secret is used to derive the encryption keys for the session

5.	The temporary private values are discarded after use

The server’s long term private key is used to authenticate the server, not to calculate the session encryption key.
