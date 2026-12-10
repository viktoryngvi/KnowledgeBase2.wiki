1. Your target range is `192.168.50.0/24`. Treating its first and last addresses as the network and broadcast addresses, how many are left for hosts?

   Answer: 254

2. Why does ARP poisoning succeed against a switched network?
   Answer: A host believes an ARP reply it never asked for 

3. Which control keeps an unknown device off a wall socket in the first place?
   Answer: 802.1X: the port authenticates the device

4. A "BadUSB" attack (such as a Rubber Ducky) bypasses firewall restrictions and antivirus checks by identifying itself to the Operating System as which type of device?
   
   Answer: A Human Interface Device (Keyboard)

5. In a BGP Hijacking attack, how does an attacker convince global routers to send traffic to them instead of the legitimate victim?

   Answer: By announcing a more specific prefix than the victim holds.

6. Why does a SYN flood exhaust a server rather than merely annoy it?

   Answer: The server keeps state for every half open connection.

7. If you are configuring a standard Packet Filtering Firewall, which of the following pieces of information can you use to create a rule? (Select all that apply)

   Answer: 
   The Transport Protocol (TCP, UDP or ICMP)
   The source IP Address
   The Destination Port Number

8. An administrator argues that because their network uses Network Address Translation (NAT), it is immune to malware infections. Is that assumption correct?

   Answer: No, because NAT only rewrites addresses; it inspects nothing

9. A resolver answers `bank.example` with an address the attacker chose. Why is that possible?

   Answer: DNS answers carry no authentication: Whoever answers first is believed. 

10. Why is it possible for a malicious actor to send an email that looks like it came from a trusted CEO (ceo@company.com) without needing to hack the CEO's account?

   Answer: SMTP does not check that the sender may use the domain in 'From:'