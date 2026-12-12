
## Lecture 2:

### Virtualization:
Virtualization is about using software to divide a machine into several virtual machines, operating systems, processes or containers.

There are several reasons to use virtualization:
1. Isolation: Limits the impact of crashes and attacks.
2. Sandboxing: Testing unknown software in an isolated environment.
3. Multi tenancy: Different users can use the machine without having access to each other's systems.
4. Costs less and makes better use of the hardware.

### Terminology:
- Host machine: The machine that runs the virtualization.
- Host OS: The operating system installed on the Host machine.
- Guest Machine: The machine that is set up on the host.
- Guest Host: The operating system inside the virtual machine.
- Hypervisor(VMM): Software that creates, runs and manages VMs.
- Orchestration: Automatic setup, scaling and networking of containers.

There are 2 types of Hypervisors:
1. Bare-metal Hypervisor: Runs directly on the hardware.
2. Hosted Hypervisor: Runs as an application on the Host OS.

### Virtualization methods:
- Full Virtualization: Guest OS runs directly on virtual hardware.
- Hardware assisted Virtualization: Uses CPU features to speed up virtualization.
- Paravirtualization: Guest OS uses special drivers or Hypercalls to communicate with the hypervisor... this can improve performance but reduce compatibility.
- OS-level virtualization: Containers share the same kernel but have isolated user space.
- Emulation: Emulates hardware and instruction sets. Can even emulate a different CPU architecture.

| Features | VM | Containers |
|------------|--------------|------------|
|Kernel | Own kernel | Shared kernel |
|Operating system | Own guest OS | Shares kernel with host |
|Resource usage | Higher | Lower |
|Startup | Slower | Faster |
|Isolation | Usually stronger | Usually weaker |

### Virtualization security Challenges:
- VM/Container Escape: When a process escapes from a VM to the host.
- Hypervisor vulnerabilities: A vulnerability in a shared layer can affect all VMs.
- Resource exhaustion: One VM uses too many shared computing resources.
- Management plane: An attack on the VM host.
- Insecure images: An image contains vulnerabilities.

### Side channel Attacks:
Obtains information indirectly by measuring the behaviour of shared hardware, e.g. cache timing.
Shared hardware includes CPU cache, branch predictors, vector units and memory controllers.

### Security by method:
- Highest security: Physical machine
- Lower security: Type 1 Hypervisor
- Even lower security: Type 2 Hypervisor
- Lowest security: Containers
- Emulation is somewhere in between. It can be designed around security but usually is not.

### Mitigating security risks:
- Patch management: Keep Hypervisors, guests and containers updated.
- Least privilege: Limit access.
- Secure configuration: Disable unused ports and features.
- Network Segmentation: Isolate management, guest and host.
- Secure images: Use trusted images and check for vulnerabilities.
- Monitoring and logging: Detect suspicious behaviour.

### What is a container:
- Filesystem: The container's files, image and writable layer.
- Network: Network interfaces, IP and ports.
- Users: User and Group ID.
- Control Groups: Limit resource usage.

### SSH and Key pairs:
- SSH provides an encrypted remote connection and shell. The public key (.pub) can be shared, while the private key stays with you and should never be given to others. The server verifies that you have the correct private key using the public key.