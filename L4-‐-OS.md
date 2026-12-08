Further Studies: Attacks from Outside the CPU

•	DMA (Direct Memory Access) Attacks: a bus master reads and writes physical memory with the kernel not in the path. Thunderspy (2020) used this over Thunderbolt on an affected laptop, locked and encrypted.

•	How does the attack work?

•	Why do neither accounts, permissions, or encryption stop it?

•	And what does stop it, short of replacing the machine?

•	Run Spycheck on your own laptop: is it affected, and now what?

====================================================================

**What is a DMA attack:** a hardware based attack where connected device reads from or writes to a computer’s physical memory, RAM , directly, bypassing the CPU and operating system.

Thunderspy was a collection of vulnerabilities discovered by security research Björn Ruytenberg in 2020. The vulnerabilities affected Thunderbolt security implementations on certain computers:

1.	An attacker gets physical access to a vulnerable laptop

2.	They connect a specially designed device through its Thunderbolt port

3.	The device exploits weaknesses in the Thunderbolt security configuration

4.	It obtains DMA access to system memory

5.	It can read or modify memory to undermine the computer’s security.

Thunderspy attacks could work even when the laptop was locked. The attacker didn’t necessarily need the victim’s password.


**Why don’t accounts, permissions or encryption stop it?**

User accounts protect who can log into the OS. File permissions protect who can access particular files. Encryption protect who can understand protected data without the key. DMA proception protects which hardware device can access physical memory. 

But an attacker can bypass these normal security mechanisms entirely by not attacking head on. 

Disk encryption doesn’t necessarily help, it protects data stored on your drive, however when your computer is running, encryption keys may be stored in RAM so the OS can access the encrypted data. If an attacker can read physical memory, they may be able to obtain those keys. That’s why a locked, running laptop can be vulnerable even if its disk is encrypted.

**What actually stops DMA attacks?**

Main protection is called IOMMU, or Input-Output Memory Management Unit. Sort of like guard between hardware devices and RAM. With an IOMMU:

•	Hardware devices are restricted to specific memory regions

•	Unauthorized memory access is blocked

•	The operating system controls which memory regions devices can access

The device cannot simply request access to any part of RAM.


Other important protections:

•	Kernel DMA protection

•	Thunderbolt Security settings

•	Disable external ports

•	Keep firmware updated

•	Shut down instead of just locking

Running Spycheck and receiving a vulnerable result does not mean files have been stolen. 
