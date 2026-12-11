## What is ARTEX
ARTEX is a self-hosted harness that is being used to automate the process of hacking.\
It's similar to an agent like Claude but with very specific skills related to cyber security.\
The danger of ARTEX is that it enables _everyone_ that has access to it, to perform attacks without any knowledge of what they are doing.\
ARTEX is fast and performs it's attacks with immense speed, which is thought to be a dangerous shift, an example:\
```
Microsoft said an ARTEX attack targeted 327 Microsoft 365 Exchange Online accounts.
At one point, the hacking tool was making 2,900 login attempts per minute, more than 111,000 in a single day.
```
Additionally, ARTEX was also used to attack South Korean financial institutions and that the personal information of 67,000 people was stolen.\
They way it did this was by scanning a popular code-sharing website and took data from a cloud password vault in just five minutes.

**Purpose of the tool**:\
ARTEX's creator, known as the user Autumn-27 says that the tool was designed for pentesting, not for helping people hack.\
It's purpose was to help people and organizations conduct security risk testing within their authorized assets and improve their security capabilities.\

---

## What could ARTEX do for an organisation testing its own service?
It could help by performing penetration testing and security risk testing on their assets to help find security flaws and holes similar to hiring a team that perform an attack.

### What does it do worse than a human team?
Even though ARTEX outperforms humans in terms of speed and parallel scale, it arguably performs worse than a human penetration testing or red team in stealth.\

Red tean's can carefully pace themselves in their approach to blend in with normal traffic to avoid triggering alarms.\
ARTEX however can fail often and loudly, triggering alarms with thousands of failed login attempts for example.

---

## Which property of ARTEX made it worth having?
Hard technical guardrails, specifically deterministic scope enforcement and pre-execution action gating.

Essentially ARTEX lacks a hard technical enforcement layer.\
It passes rules to it's LLM agents purely as text instructions.\
Because an autonomous agent can hallucinate, misinterpret or ignore advisory prompts, running ARTEX against a real environment carries a high risk of unauthorized data access or accidental outages.

### What made it impossible to leave available?
People were abusing it to perform attacks in scale on businesses and individuals without needing technical knowledge.\
As such, giving the public a tool of this calibre, despite it's intentions, meant that it couldn't be left alone and available.

### Around 1500 clones remain on GitHub, many probably backdoored, who's running it now and on whose machine?
Currently ARTEX is being operated by a fractured ecosystem of state-aligned espionage groups, financially motivated cybercriminals, commercial Chinese cybersecurity firm, and independent open-source developers.\

Mostly running on compromised servers, cheap VPS infrastructure and exposed Docker containers.

