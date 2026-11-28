1. What is the fundamental concept of virtualisation?

   Answer: Creating a software-based, isolated computer system that runs on a physical machine.

2. Which of the following are primary benefits of using virtualisation over individual physical computers? (Select all that apply)

   A crash or a compromise in one workload stays away from the others.
   Tenants who never meet each other can share one machine safely.
   Unknown code can be run and thrown away without risking the host.

3. Which virtualisation method is characterised by the guest operating system being modified or having special drivers to communicate directly with the hypervisor for better performance?

   Answer: Paravirtualisation

4. Regarding OS-Level Virtualisation (Containerisation), which of the following statements are true? (Select all that apply)
   An image carries the application and its dependencies, so it runs the same on a laptop and on a server.
   Containers are fundamentally less isolated than traditional Virtual Machines due to a shared kernel.
   Containers offer extremely lightweight and fast startup times.

5. What is "VM/Container Escape" in the context of virtualisation security?

   Answer: An attacker leaving a guest VM or container to control the host.

6. When comparing the inherent isolation mechanisms, which of the following typically offers the least level of isolation among the common virtualisation methods discussed?

   Answer: OS-Level Virtualization (Containerisation)

7. For OS-based virtualisation (containers), what is the primary purpose of "orchestration"?

   Answer: To automate deploying, scaling and networking containers and hosts.

8. In a multi-tenant cloud environment, what is the primary concern with side-channel attacks in virtualisation?

   Answer: A malicious VM inferring a neighbor's data from shared caches and timing.

9. What is the main security risk associated with using untrusted or vulnerable container images from public repositories?
   Answer: They may carry malware, unpatched flaws or a bad configuration onto the host.

10. Which of the following are crucial mitigation strategies for enhancing virtualisation security? (Select all that apply)
   Segmenting management networks from guest networks.
   Implementing strong access control for management interface.
   Regularly patching hypervisor, hosts and guests.