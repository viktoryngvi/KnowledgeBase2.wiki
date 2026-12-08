* Side channels and shared hardware Compare
  Meltdown, Spectre, and Downfall. What do they
exploit, what can they reveal, and how do they
challenge isolation between VMs?

* Can you trust a container image? How could an
 image be compromised before it runs? What can
 provenance, signatures, version pinning, and
 scanning protect against – and what might they
 miss?

============================================

All 3 are hardware-level security vulnerabilities involving modern CPUs. They exploit something called speculative execution or out-of-order execution, but in different ways.

Important to know first: CPU isolation. Physical server running two virtual machines. The hypervisor is responsible for keeping the virtual machines separate, ideally VM 1 cannot access VM 2’s memory and vice versa and neither can access the hypervisor’s protected memory. But problem: even though the software enforces those boundaries, the VMs may share the same physical CPU resources. 

**Meltdown**: exploits speculative execution and a flaw in in how certain Intel CPUs handled permission checks during out-of-order execution. Simplified: Normally, an application is not allowed to read protected kernel memory. But Meltdown demonstrated that an attacker could cause a CPU to temporarily access data it should not be allowed to access before the permission violation was fully handled. 

It can reveal:

•	Operating system kernel memory

•	Passwords and other sensitive information stored in memory

•	Other data that should be protected by memory access permissions

VM Isolation: On affected systems, Meltdown could allow an attacker running unprivileged code to read privileged memory, including memory  belonging to the host operating system. A compromised host or hypervisor can potentially expose information belonging to multiple VMs. 

An important distinction: Meltdown's original impact was primarily on isolation between user applications and the operating system kernel, rather than a universal ability for one VM to read another VM's memory directly.


**Spectre**: exploits branch prediction and speculative execution. Modern CPUs try to predict which instructions a program will execute next so they can work faster instead of waiting for every decision to be resolved. A CPU might predict that user_is_authorized is true and begin executing the instructions inside the condition before it knows the actual result. Spectre tricks CPU into making incorrect predictions, potentially causing it to temporarily execute instructions that access sensitive information. Even if the CPU later discards the speculative results, traces can remain in the CPU cache. An attacker can measure those traces to infer the secret data.
It can reveal:

•	Passwords and authentication information

•	Sensitive application data

•	Data belonging to other processes 

•	Potentially privileged information, depending on the attack and processor
 
VM Isolation: Say that two customers share same physical server. A spectre attack can potentially exploit shared CPU prediction mechanisms to influence a victim’s speculative execution and leak information across security boundaries. In other words, an attack on one VM may be able to obtain information from another VM under suitable conditions. And unlike Meltdown, Spectre can affect a much wider range of processors, including Intel, AMD, ARM processors.

**Downfall**: it exploits a particular CPU instruction called GATHER, used by Intel processors to collect data from multiple memory locations. The problem involves internal CPU register buffers, they temporarily hold data while CPU processes instructions. Under certain circumstances, GATHER can expose data left behind in these internal buffers by previous operations. An attacker can exploit this behavior to retrieve information that should belong to another security domain. 
What it can reveal:

•	Cryptographic keys

•	Passwords and other sensitive information

•	Data belonging to other processors 

•	Data belonging to other Virtual Machines

•	Sensitive information processed by the operating system 


**VM Isolation**: Say that VM 1 and VM 2run on same physical intel processor. VM 2 processes sensitive information like encryption keys. An attacker inside VM 1 can exploit the CPU’s internal register buffers to obtain info left behind by VM 2. The attacker does not necessarily need direct access to VM 2’s memory. The attacker exploits information leaking through shared internal CPU structures. Meaning even though hypervisor correctly separates the VMs memory, the CPU itself can still leak information across those boundaries. Downfall primarily affects Intel Processors, some Skylake through Tiger Lake generations. Intel released microcode mitigating for affected processors. 


Container Image
Container image is a package containing everything needed to run an application. It could contain:

•	A minimal Linux filesystem

•	A Python installation

•	Required Python libraries

•	Your application code

•	Configuration files 

**Compromised before it runs**: An attacker can create an image containing malicious code, like a hidden backdoor, a program that steals credentials or a script that secretly collects sensitive information.
Provenance: knowing where an image came from and how it was created. It can help establish if the image file is an actual Ubuntu image. 
Provenance can protect against: 

•	Images from unknown sources

•	Unauthorized build processes

•	Unexpected modifications during the build process

•	Some software supply-chain attack

What it might miss: An image can have legitimate provenance and still contain malicious code. For example, the original source code might already have been compromised. Provenance tells you about the origin and build process. It doesn't automatically prove that the software is harmless.


**Signatures**: helps verify the authenticity and integrity of an image. 

1.	Developer creates an image

2.	Developer signs the image

3.	You download the image

4.	You verify its signature

5.	You confirm that it matches the signed image

What it can protect against: 

•	Unauthorized modifications 

•	Image tampering after signing

•	Some impersonation attacks, provided the signing identity is properly verified


What it might miss: 

•	Signature does NOT guarantee the image is safe

•	A developer may accidently include malware in an image and sign it

•	Signature is still valid!


**Version Pinning:** specifying exactly which version of an image or dependency you want to use. Example: FROM ubuntu: 24.04

Can protect against:

•	Unexpected changes to image versions

•	Unexpected updates to dependencies 

•	Some attacks involving malicious replacement of a moving image tag

•	Inconsistent builds between different environments


What it might miss:
Pinning an image does not make it secure. You can pin an image that that already contains a vulnerability. You will continue to use that version until you deliberately update it. This is why version pinning needs to be combined with regular security updates.


**Scanning:** inspects an image contents, including installed packages and dependencies. 
They look for:

•	Known vulnerabilities (CVEs)

•	Outdated software

•	Exposed secrets, such as passwords or API keys

•	Misconfigurations

•	Potentially malicious files, depending on the scanner


It can protect against:

•	Known vulnerabilities in installed packages.

•	Some accidentally included secrets.

•	Some insecure configurations.

•	Some known malicious components, depending on the scanner.

What might it miss?

•	Previously unknown vulnerabilities (zero-days).

•	New or modified malware.

•	Malicious behaviour that only appears when the container runs.

•	Vulnerabilities that the scanner cannot identify.

A clean scan does not mean an image is guaranteed to be safe.
	

•	Provenance establishes where the image came from and how it was built.

•	Signatures verify authenticity and integrity.

•	Version pinning ensures that a specific version or image digest is used.

•	Scanning identifies known vulnerabilities, exposed secrets and other suspicious components.

