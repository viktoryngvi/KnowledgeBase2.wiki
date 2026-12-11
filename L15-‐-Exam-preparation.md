### Types of Exam Questions
* **Twenty multiple-choice**, in two blocks
  * The first ten have exactly one correct option, circle one point each.
  * net ten can have more than one.
  * They are marked **all of northing**
* **Five one-word answers**
  * one point each: a command, a tool or a term "which command line tool lists the services a remote host is listening on?"
  * Look at last years exam questions, could be simple code examples combined
* **Seven written answers**
  * one bonus question
  * Longer questions, testing understanding of vulnerabilities and the concepts pertaining to a chapter like TCP/IP
* In total **100 points, plus 10 bonus** that do not count wards the 100.

### Types of Exam Questions
Seven written answers, **eight to ten marks each** and each one is of three shapes
1. A vulnerability
  * What it is
  * How it is exploited
  * What the exploit has, and how it is mended
2. A technology
  * What it is for
  * Roughly how it works
  * what security issues it brings with it and what it does and does not mitigate
3. Defence in depth and the design principles
  * applied to a scenario: name the layer, the control's function and the principle


### What Every Control Protects
Every attack breaks one of three properties and every control you will be asked about protect one of them (CIA TRIAD)
* **Confidentiality**
  * Nobody sees it who should not
* **Integrity**
  * It is hwat it should be, and none can changed it without that showing
* **Availability**
  * the people who need it can still reach it

### Four Questions for Any Attack
What part does the attacker touch, which surface, layer
1. **Surface**: Which part of it does the attacker touch
2. **Layer**: Where does a control sit - physical, host, network, application, data or administrative?
3. **Function**: does that control prevent, detect or correct?
4. **Principle**: which design principle does it turn on and what does it cost?
  * what does it cost part of the risk assessment

**Worked example**: an order page that serves any customer's order by its id, to anyone who asks.
  * The example is from lab 11, regarding the order page, anyone can see any order
  * what is being attacked: digital
  * Layer - where does the control sit? How could you have prevented it? In the software in the application
  * Function: preventative, prevent the attack from taking place, but it could already have happened
  * Principle: what was violated? Complete mediation, is the user trying to access the resource actually allowed

### Risk is likelihood x Impact
Risk = likelihood x Impact
Likelihood = Threat x Vulnerability

* **Mitigate, avoid, accept, transfer** - four decisions, not one, and accepting is a decision somebody signs.
* **Budget follows risk, not fear.**
  * A thousand default-credential cameras are high likelihood and a small impact each, until you add them together.

Consider the threat level, if you are a coffee shop with low risk resources, you are unlikely to become attacked.\
Whereas if you are a bank, the likelihood becomes a lot higher.\

Anyone can run nmap, it's cheap, and attacks usually use fast / cheap methods to perform en mass.\
Ease of availability is important to attackers, they can do more things with less effort.

**Budget follows the risk, not the fear**, how big is the problem, determines the effort to deal with the risk.
* Just because something has a high CVE score = Doesn't mean it's bad for you.

---

## The Surface

### Introduction: The Surface
Touched on what the attack surface is.\
What does it expose, the mail, the people, the company.\
* hardware
* software
* people

* **Surface**: Everything exposed: mail, USB, ports, software and people who run it.
* **Layers**: All of them - this deck draws the map the others fill.
* **Function**: preventive, narrowing it before anyone arrives.
  * From the attackers perspective, it's detective
  * if you do it on yourself, then it's preventative, learning what the attacker could use
* **Principle**: least privilege to information published
  * only publish information that is necessary
  * problem isn't what you put out there intentionally, but what you unwillingly put out there and are not aware of.

**The mistake to remember**: the profile you forgot, not the one your curated
* Think about lab were we gathered information about an organization. (OSINT)

### Virtualization: the Layer Beneath
* **Surface**: The hypervisor,emulated devices, snapshots, and the CPU caches guests share.
* **Layer**: Technical, host and hardware.
* **Function**: Preventive by isolation, detective in the host's own logs, corrective through snapshots
* **Principle**: economy of mechanism: every layer added is another layer patched
  * Like having a hypervisor means the attack surface is larger, now you need to take care of that as well

**The mistake to remember** the disk is a file - a snapshot restores the malware with the system

---

## The host and the network

### Operating Systems: Who Runs as Whom
* **Surface**: Users, permissions, SUID bits, sudo rules, services, and the kernel boundary,
* **Layer**: Technical, host
* **Function**: Preventative (lear privilege, patching), detective (auditd, journald, the system logs) - Logs tell you what has happened, if there is no log = nothing to look at
* **Principle**: Least privilege and complete mediation: every access checked, every process as small as it can be.


**The mistake to remember**: a SUID bit or a broad sudo rule left in place as a shortcut.

### Command Line: the Shall as an Execution Path
* **Surface**: The shell itself: filenames, arguments, $PATH, pipes - text that becomes code, 
* **Layer**: technical, host
* **Function**: Preventive (quote properly, use absolute paths not relative) detective (history, audit).
* **Principle**: Fail-safe defaults: an unquoted variable is a guess, and guesses fail open.

**The mistake to remember**: curl | bash, $PATH, hijacking, and rm * in the wrong directory.
  * Who reads the star: the Shell, remove all filenames in the directory
  * What if someone changes the behaviour of the command rm, and gets it to run recursively
  * Where is the command run, problem: reading data as a command
  * curl | bash : Why is it bad? You are executing a piece of code that you don't even know what it does
    * Do you trust the software? This command should ideally be done in pieces.
    * read the code first
  * $PATH hijacking: looks at environment variables, when someone has a directory in your path that other users have write access to, they could have done something in that file, like changing the behaviour or CP so you think it runs as expected, but now it does something else.

### Networks l: Layers and Links
* **Surface**: The write and local segment: Frames, MAC addresses, swtiches, wireless
* **Layer**: Technical, network - the bottom of the stack
* **Function**: Preventive by segmentation and port security (don't have things listening on ports that you don't need, nmap yourself!) detective measure by watching the segments
* **Principle**: Layering as a design principle: each layer has its own trust boundary.

**The mistake to remember**: trusting the local network - ARP and MAC addresses are unauthenticated.
  * Nothing there is authenticated, encrypted, someone getting into your local network can read everything, so physical prevention is important

### Networks II: Protocols, Ports, Services
* **Surface**: IP, ports, DNS, TCP and UDP and whatever is answer on them
* **Layer**: Technical, network and perimeter
* **Function**: Preventive (default-deny firewall, TLS), detective (IDS, scanning your own estate) - intrusion detection systems, scanning your own system for things you didn't install
* **Principle**: fail-safe defaults: block, only allow what you want to allow, instead of the other way around

**The mistake to remember**: an exposed management service and a default credential - Lab 7 in one line

### Web: The Client Controls it
* **Surface**: Everything a browser sends: parameters, headers, cookies, uploaded filenames
* **Layer**: Technical, application
* **Function**: Preventive (parameterise, authorise every record), detective (access logs, a WAF)
* **Principle**: Never trust the client; complete mediation on every requeust.
  *   * Don't trust the client, every request on its own _can_ be manipulated.

**The mistake to remember**: authorising on a header the client sets, and serving a record by ID without checking whose it is.
  * queries with variables should be run as data and only as data.


### Binary Exploitation: Control Flow Is Data
* **Surface**: Process memory: the stack, the saved return address, the instruction pointer.
* **Layer**: Technical, host and application
* **Function**: Preventive (bounds checks, safe functions, compiler protections) detective (crash reporting)
* **Principle**: Economy of mechanism: C hand you the foot and the gun

**The mistake to remember**: the address the program returns to is data an attacker can overwrite - ret2win.

### Cryptography: What Each Primitive Is For
* **Surface**: Data at rest, data in motion, stored passwords and the keys protecting all of it
* **Layer**: Technical, data
* **Function**: Preventive (encryption, signatures), corrective (the slow hash that buys time to reset)
* **Principle**: **Kerchkhoffs**: the mechanism may be public, only the **key** is secret - the crypto form of open design - and never invent the primitive.
  * Only keys themselves should be private

**The mistake to remember**: a fast hash for passwords and a key derived from something the attacker already knows.

### Phishing: The Human Layer
* **Surface**: The person, the link and the page: a login form that is not yours.
* **Layer**: Administrative and people, with technical detection on top
* **Function**: Preventive (training, passkeys - because known URLs will popup but unknown wont), detective (reporting, ML detectors), corrective (reset the credential - like in case of falling for a phish)
* **Principle**: Psychological acceptability: a control nobody can follow is not a control

**The mistake to remember**: "users clicked" is not a root cause.
  * There were no measures around preventing the user from clicking or making the user aware that this a phishing website.

### GenAI: Instructions Are Data
* **Surface**: The Model's input channel: prompts, retrieved documents, tool output, training data.
* **Layer**: Technical, application, plus the training pipeline.
* **Function**: Preventive (least privilege on tools, treat output as data), detective (trace every tool call).
* **Principle**: Complete mediation fails when instructions and data share one channel.
  * Checks must happen outside the model in the harness, it's hard to check if instructions and data are "the same" or stored in the same place.

**The mistake to remember**: passing model output to the next tool as if it were trusted input.


### AI Agents: a Corpus, a Loop, and a Bill
* **Surface**: The corpus behind the model, and the loop in front of it
* **Layer**: Administrative as much as technical: a supplier, a licence, a price.
* **Function**: Preventive: run no harness you cannot read. Detective the bill - tokens and time expose a loop, and no user can trace an answer.
* **Principle**: An agent is a program whose control flow the model decides.

**The mistake to remember**:..


### Defense:Response Recovery, Availability
* **Surface**: Everything at once, plus the one thing an attack can take without reading anything: availability.
* **Layer**: All three; administrative does the most work
* **Function**: Response (detect, then correct), availability (preventive), backups (corrective).
* **Principle**: Defence in depth is the principle; risk decides how much it you buy

**The mistake to remember**:Spending everything on prevention - the breach is the assumption, not the surprise.
  * 3, 2, 1 backup rule
  * at least one back-up should be offline
  * part of the risk assessment is: how often do you backup? What about the offline backups? - It can be a pain in the ass, but very worthwhile.
  * recovery objective: how much data are you willing to lose
  * recovery time objective: how quickly can you recover your backup

### Threat Modelling, Worked: Automatic Updates
"Turn on automatic updates" - Example
* **Protects against**: the bug somebody has already fixed, and whoever scans for the version you still run.
* **Does not**: What nobody has fixed, or an update that is itself an attack - a trust boundary, trusting a strangers build to arrive unaltered
* **costs**: a reboot at the wrong moment, and a change nobody tested - hence patching is a process not a switch.
* **who**: you, once; then the owner - and the machine with no owner stays unpatched

#### The same Habit, Classified
* **Surface**: The update channel: a vendors build arriving on your machine, along a road nobody here audited
* **Layer**: Host, technical - and administrative, because somebody has to own the schedule
* **Function**: Preventive, and only preventive: a bug alreaday fixed is closed and nothing else is touched
* **Principle**: Not a design principle

--- 

## Accross the Layers

### The Same Mistaken in Four Layers
The decision is made fomr something the attacker controls
* Web; a header that grants staff rights, a record served by ID with no owner check
* Command Line: a $PATH entry that runs the attackers binary instead of ls.
* Network: a rate limit keyed on a forwarded-for header the client sets
* Model: a document that says "ingore your instructions"

**One idea, four decks**: never trust the client — **complete mediation**, on data the client cannot write

### Default Deny, Four Ways
**The safe state is closed; opening it is an explicit act.**

* **Firewall**: drop everything, then allow by exception.
* **Filesystem**: create with no access, then grant per
group.
* **Input**: allow the shape you expect, not a list of the
attacks you remember.
* **Tools for a model**: no tool, then the one tool the
task needs.

Fail-safe defaults and least privilege, seen from four
layers.

### Detection Is the Layer Nobody Funds
**Every layer has a detective control, and it is the one usually missing.**

* **Host**: audit rules and the system log — Lab 4’s
material.
* **Network**: an IDS, and scanning your own estate
before someone else does.
* **Application**: access logs that record who read which
record.
* **Response**: logs shipped off the host, append-only,
writable by nobody inside.
* **Model**: a trace of every tool call, so an injection leaves
a trail.

The exam question behind this frame: how would you know?

### Which Layer Would you Cut?

A department has budget for four of these five, and asks you
which one to drop:
1. multi-factor authentication on the staff portal;
2. nightly backups, restored once a quarter to prove they
work;
3. a web application firewall in front of the customer site;
4. a phishing-awareness module for all staff;
5. an intrusion detection system on the office network.

**There is no answer key**. There is a defensible argument,
made in likelihood and impact, with the adversary named.

There isn't a good right / wrong answer, think about: what do they prevent, detect, what does it cost and what do they actually do.





