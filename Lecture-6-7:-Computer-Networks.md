# Computer Networks Part 1

## Table of Contents
1. [Network Structure & Components](#1-network-structure--components)
2. [Layered Architecture & Packet Switching](#2-layered-architecture--packet-switching)
3. [Core Networking Problems & Solutions](#3-core-networking-problems--solutions)
4. [Physical & Data Link Layers (Layer 1 & 2)](#4-physical--data-link-layers-layer-1--2)
5. [Layer 1 & Layer 2 Vulnerabilities & Defenses](#5-layer-1--layer-2-vulnerabilities--defenses)

---

## 1. Network Structure & Components

### Local Area Networks (LAN)
**Definition:** _A Local Area Network (LAN) is a collection of devices (computers, phones, printers, consoles) interconnected within a limited physical area—such as a home, office, or campus—via Ethernet cables or Wi-Fi through switches and routers._

| Device / Term | Definition & Function |
| :--- | :--- |
| **LAN Switch** | Forwards data frames directly to the specific physical port connected to the destination MAC address within a local network. |
| **Router** | Connects distinct networks together and determines the optimal path (next hop) a packet must take across networks to reach its destination. |
| **Access Point (AP)** | A transceiver device that bridges wireless (Wi-Fi) devices into a wired local network. |
| **NAT (Network Address Translation)** | Translates private, non-routable local IP addresses (e.g., `192.168.1.x`) into a single public IPv4 address. Created to mitigate IPv4 address exhaustion, allowing an entire household or organization to share one public IP. |
| **Home Router** | An all-in-one consumer appliance combining a **LAN switch**, **Wireless Access Point (AP)**, **Router**, **NAT**, and a basic stateful **Firewall**. |

### Structure of the Internet
The **Internet** ("interconnected networks") is a global network of networks linking local access technologies (fiber, DSL/telephone cable, cable TV, 3G/4G/5G cellular, and satellite) to the global backbone:
- **ISP (Internet Service Provider):** Commercial or institutional entities that provide end-users and organizations with access to the broader internet.
- **AS (Autonomous System):** A large network or collection of IP prefixes under a single administrative control (such as major ISPs, tech giants, or universities) that enforces routing policies and traffic peering agreements.
- **IX (Internet eXchange):** Physical infrastructure hubs where multiple Autonomous Systems interconnect directly to exchange traffic efficiently without paying third-party transit fees.

---

## 2. Layered Architecture & Packet Switching

### OSI vs. TCP/IP Reference Models
Layered models break complex network communication into modular abstractions. *(Note: Real-world implementations do not always strictly adhere to layer boundaries—"it's just a model.")*

| Layer # | OSI Model | TCP/IP Model | Primary Responsibility & Examples |
| :--- | :--- | :--- | :--- |
| **7** | **Application** | **Application** | End-user protocols and data formatting (`HTTP`, `DNS`, `SSH`). |
| **6** | **Presentation** | *(Merged into Application)* | Data translation, encryption/TLS, and compression. |
| **5** | **Session** | *(Merged into Application)* | Session establishment, maintenance, and synchronization. |
| **4** | **Transport** | **Transport** | End-to-end process delivery, reliability, and port multiplexing (`TCP`, `UDP`). |
| **3** | **Network** | **Internet** | Logical addressing and cross-network routing across multiple hops (`IP`, `ICMP`, `BGP`). |
| **2** | **Data Link** | **Link** | Node-to-node frame delivery across a single physical link (`Ethernet`, `Wi-Fi`, `ARP`). |
| **1** | **Physical** | *(Merged into Link)* | Raw bit transmission (`1`s and `0`s) via electrical voltages, light pulses, or radio waves. |

### Packet Switching
- **Mechanism:** Large data streams are segmented into smaller, discrete **packets**. Each packet travels independently across a chain of intermediate links and routers (e.g., `Host -> Home Router -> ISP Router -> AS Core -> Destination Router -> Host`).
- **Dynamic Paths:** Individual packets belonging to the same transmission may take completely different routes to avoid congestion or link failures; the receiving host reassembles them in the correct order.

---

## 3. Core Networking Problems & Solutions

### 1. Identity & Addressing
How a specific device is identified among billions of connected endpoints:

| Scope / Layer | Identifier | Mechanism & Security Risks |
| :--- | :--- | :--- |
| **LAN (Layer 2)** | **MAC Address** | A 48-bit physical hardware address (e.g., `00:1A:2B:3C:4D:5E`) burned into the **Network Interface Card (NIC)**. Flat and non-hierarchical—usable only on a local link because it contains no routing location data. |
| **Internet (Layer 3)** | **IP Address** | A logical, hierarchical address (`IPv4` or `IPv6`) grouped into **subnets** that encode topological location, allowing routers to forward packets across the globe. |
| **Application (Layer 7)** | **Domain Name** | Human-readable names (e.g., `ru.is`) resolved to IP addresses via **DNS (Domain Name System)**.<br>**Risk:** Standard DNS queries/responses are unauthenticated. Attackers can forge responses via **DNS Cache Poisoning** to redirect victims to malicious servers.<br>**Defense:** Cryptographic certificates (**TLS/HTTPS**) verify server identity at the application layer even if DNS is compromised. |

### 2. Finding the Path (Forwarding & Routing)
- **Layer 2 (Local Network):** Switches maintain a **MAC Address Table** mapping MAC addresses to physical switch ports. If a destination MAC is unknown, the switch **broadcasts** the frame to all ports; if the destination is outside the local subnet, the frame is sent to the **Default Gateway** (router).
  - *Attack:* **MAC Flooding** overwhelms the switch's memory, forcing it to fail open and broadcast all traffic to every port (enabling sniffing).
- **Layer 3 (Internet):** Routers maintain **Routing Tables** specifying the "next hop" for destination IP prefixes, dynamically learned from neighboring routers using protocols like **BGP (Border Gateway Protocol)**.
  - *Attack:* **BGP Hijacking** injects false routing announcements to divert global internet traffic through an attacker's Autonomous System for eavesdropping or Man-in-the-Middle (MitM) interception.

### 3. Application Multiplexing
- **Ports:** Once a packet reaches the destination IP, a 16-bit port number determines which local application receives the payload:
  - **Well-Known Ports (`0–1023`):** Reserved for standard services (e.g., `HTTP`: `80`, `HTTPS`: `443`, `SSH`: `22`).
  - **Ephemeral Ports (`1024–65535`):** Dynamically assigned temporary ports used per outbound client connection.
- **Socket:** The unique tuple of `IP Address + Port` (and transport protocol) defining one endpoint of a network connection.
- **Security Context:** Every open port exposes listening application code to untrusted network input—making port scanning (e.g., `Nmap`) a foundational reconnaissance step.

### 4. Communication Language (Protocols)
**Definition:** _A network protocol is a formal set of rules defining the **syntax** (message format), **semantics** (meaning of fields), **timing** (transmission speed and timeouts), and **expected behavior** when two entities exchange messages._
- **Security Context:** Many vulnerabilities arise when software implementations blindly assume the remote peer will follow protocol rules rather than sending malformed or out-of-order inputs.

---

## 4. Physical & Data Link Layers (Layer 1 & 2)

### Physical Layer (Layer 1)
- **Core Functions:** Transmitting raw bits (`1`s and `0`s) over a physical medium, synchronizing sender/receiver clocks, and encoding signals (voltage levels like `+5V`/`0V`, optical light pulses, or RF radio waves).
- **Physical Security Axiom:** *"Physical access beats every software control."*
  - **Wiretapping:** Unshielded copper cables emit electromagnetic radiation that can be passively sniffed without cutting the wire.
  - **Jamming:** Flooding a shared medium (especially wireless RF) with noise to cause a physical Denial of Service (DoS).
  - **Rogue Devices:** Any unauthorized device plugged into an active Ethernet wall jack bypasses perimeter firewalls directly into the internal LAN.

### Data Link Layer (Layer 2)
- **Core Functions:**
  - **Node-to-Node Delivery:** Moving frames between directly connected interfaces on the same local network.
  - **Framing:** Marking the start and end boundaries of packets within a continuous stream of raw bits.
  - **Error Detection & Correction:** Detecting or fixing bits flipped or dropped due to interference (e.g., via CRC checksums).
  - **Medium Access Control (MAC) & Multiplexing:** **Multiplexing** allows multiple devices to share a single communication medium (such as Wi-Fi airwaves or a shared bus) simultaneously; MAC rules govern who can transmit and when to avoid collisions.
  - **Flow Control:** Regulating transmission rates so a fast sender does not overwhelm a slower receiver's buffer.

### Common Link Layer Protocols
| Protocol | Standard / Scope | Mechanism |
| :--- | :--- | :--- |
| **Ethernet** | IEEE `802.3` (Wired LAN) | Originally built for shared coaxial buses using collision detection (**CSMA/CD**); modern switched Ethernet operates as full-duplex point-to-point links. |
| **Wi-Fi** | IEEE `802.11` (Wireless LAN) | Shared radio medium where frames are broadcast to all receivers in range; uses collision avoidance (**CSMA/CA**). |
| **Bluetooth** | IEEE `802.15.1` (PAN) | Short-range personal area network using a coordinator/peripheral model and Frequency-Hopping Spread Spectrum (**FHSS**) to avoid interference. |
| **USB** | Wired Peripheral Bus | Host-controlled polling architecture—peripheral devices only transmit when explicitly polled by the host controller. |
| **ARP** | Address Resolution Protocol | Resolves a known local **IPv4 address** to its corresponding **MAC address** by sending a Layer 2 **broadcast** query to all hosts on the subnet. |

---

## 5. Layer 1 & Layer 2 Vulnerabilities & Defenses

### Attack Vectors & Architectural Weaknesses

| Domain / Attack | Mechanism | Security Impact & Mitigation |
| :--- | :--- | :--- |
| **ARP Poisoning (Spoofing)** | Attacker sends unsolicited, forged ARP replies across the LAN claiming *"I am the router"* to the victim and *"I am the victim"* to the router. | **Impact:** Positions the attacker as a **Man-in-the-Middle (MitM)**, intercepting, reading, or modifying all local traffic.<br>**Defense:** Enable **Dynamic ARP Inspection (DAI)** on switches or configure static ARP entries on critical hosts. |
| **MAC Flooding** | Attacker floods a switch port with thousands of frames containing random, forged source MAC addresses per second. | **Impact:** Exhausts the switch's fixed-size MAC address table; the switch fails open into hub mode, broadcasting all traffic to every port.<br>**Defense:** Configure **Port Security** on switches to cap the maximum number of MAC addresses learned per port. |
| **Bluetooth Design Flaws** | 1. **Economy of Mechanism:** Dual stacks (Classic + LE) and dozens of profiles multiply the attack surface.<br>2. **Complete Mediation:** Pairing persists indefinitely beyond a single session.<br>3. **Fail-Safe Defaults:** Encryption/authentication is negotiated rather than mandatory (*"Just Works"* mode).<br>4. **Least Privilege:** Trust is granted per device rather than per capability (e.g., a paired audio speaker can impersonate a HID keyboard). | **Impact:** Enables remote code execution and keystroke injection exploits (e.g., *BlueBorne*, *BleedingTooth*, *BIAS*, *KNOB*).<br>**Defense:** Disable Bluetooth when unused, unpair untrusted devices, and keep OS firmware patched. |
| **Rogue Access Points (Evil Twin)** | Attacker sets up a fake Wi-Fi AP answering client probe requests (e.g., spoofing *"Starbucks-Guest"*). | **Impact:** Captures unencrypted traffic, spoofs DNS responses, and serves fake captive portals to harvest credentials.<br>**Defense:** Prefer cellular (`4G/5G`) over public Wi-Fi, use a trusted **VPN**, and verify HTTPS certificates. |
| **Wi-Fi Deauthentication** | Attacker transmits spoofed, unauthenticated `802.11` management deauth frames to kick clients off a legitimate AP. | **Impact:** Causes wireless Denial of Service or forces clients to automatically reconnect, allowing the attacker to capture the WPA2/WPA3 handshake for offline password cracking.<br>**Defense:** Enable **Protected Management Frames (802.11w / WPA3)**. |
| **Physical Interface Trust (BadUSB)** | A malicious USB flash drive reprograms its controller firmware to masquerade as a **Human Interface Device (HID)** keyboard. | **Impact:** Operating systems trust physical keyboard input implicitly, allowing the device to type and execute malicious scripts within seconds.<br>**Defense:** No reliable OS-level software fix exists—physically block/disable unused USB ports, enforce device control policies, and train users never to plug in unknown USB devices. |
| **Unauthorized Wall Jacks** | Plugging an unauthenticated laptop or drop-box into an exposed internal Ethernet port. | **Impact:** Grants direct Layer 2 access inside the network perimeter.<br>**Defense:** Enforce **IEEE 802.1X** port-based network access control to authenticate devices before enabling switch ports. |

---
*Wiki page was created with the help of generative AI.*  
*Raw lecture notes can be found here: [Lecture_6](https://github.com/viktoryngvi/KnowledgeBase2/blob/main/Raw_Lecture_Notes/Ragnar23_L6.txt)*