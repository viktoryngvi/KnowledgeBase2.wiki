1. In the context of password storage, what is the purpose of "Salting"?
   
   Answer: To add random data before hashing, so precomputed tables fail.

2. A project publishes a large file for anyone to download. Users must be able to check that it really came from the project, without being given any secret. What does the project publish alongside the file?

   Answer: A signature over the file, made with the project's private key.

3. A web application stores each password as SHA-256 of the password plus a per-user salt. Logging in is fast. What is the weakness?

   Answer: A general-purpose hash is cheap, so each guess is cheap to check.

4. Flame in 2012 got Windows to accept a certificate that chained to a Microsoft root and signed malware with it. Which property of the hash had failed?

   Answer: Collision resistance, because two different files shared a digest.

5. A program makes a session key with its language's usual random function, seeded from the clock. What is wrong with that?

   Answer: The output follows from the seed, so the key can be recomputed.

6. A server presents a self-signed certificate. What does replacing it with one issued by a certificate authority actually buy?

   Answer: A client that trusts the authority accepts the key without warning.

7. Two parties agree a key over a channel that an eavesdropper can read in full. What does the exchange not tell either of them?

   Answer: That the party at the other end is who they think it is.

8. Bob receives a message and a code computed under the key he shares with Alice. He is confident Alice sent it. Can he prove that to Charlie?

   Answer: No, because Bob holds that key too, so he could have produced it.

9. TLS agrees a key with asymmetric cryptography and then protects the traffic with a symmetric cipher. Why not use asymmetric cryptography for the traffic as well?

   Answer: Asymmetric encryption is slow and suits small inputs only.

10. Eight CA keys sat in trust stores for about eighteen months before anyone noticed. What check, made when the certificate was issued, would have caught them?
   Answer: Verifying the private key is a full-length number before signing it.