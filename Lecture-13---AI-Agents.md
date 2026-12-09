```
When reading the news, when there is a paragraph and an article that ends in a question mark, 
the answer is almost always no, takeaway for AI, will we be saved? Spoiler alert: No.
```

---

## AI Whistlestop Tour

### Rapid evolution over the last 10 years

* Reinforcement Learning
* Evolutionary Programming/Genetic Algorithms
* Feedback Learning
* Deep Learning
* Human in the Loop (HITL)
* Retrieval-Augmented Generation (RAG)
* Simultaneously increasingly large quantities of data collection...
  * Computer logs
  * Photographs and Film
  * Subtitles on TV/Films
  * Sensor data (temperature, climate, medicine..)

Huge amounts of data is being collected all over, look at discord, spotify, petabytes of data.
This is what AI uses to learn, think about that.

### AI is not just one computer technique.. (ai generated)

Methods for finding solutions within large search or decision spaces
* combinatorial optimization
* mathematical optimization
* bayesian optimization
* evolutionary algorithms
* genetic programming
* genetic algorithms
* particle swarm optimization
* ant colony optimization
* simulated annealing
* monte carlo tree search
* constraint optimization
* neural architecture search
* multi-objective optimization
* black-box optimization

Notes above are AI generated, this is asking ChatGPT what techniques are used to create an "AI".
It's not just _one_ computer technique, it's multiple.

### Chatgpt prompt: "Slide summing up AI techniques"

<img width="504" height="292" alt="image" src="https://github.com/user-attachments/assets/fed8a7a2-26c1-47ab-8569-4815f1f6f8d9" />

This is what you get when asking AI to create slides, as seen in the image.


### Robotics and Embodied AI

AI systems that perceive, reason, and act in physical environments
* Robot perception
* Robot manipulation
* Motion planning
* navigation
* simultaneous Localization and Mapping (SLAM)
* Autonomous Vehicles
* Drone autonomy
* humanoid robotics
* robot learning
* vision-language-action models (VLAs)
* sim-to-real transfer
* embodied reinforcement learning
* multi-robot coordination
* human-robot interaction
* soft robotics intelligence

### How does AI provide this answer (officially)?

<img width="514" height="319" alt="image" src="https://github.com/user-attachments/assets/c9507a2f-5d29-42f0-93ec-7cf05e600e45" />

How does ChatGPT give us a human-like answer?
* There are huges amount of data that are gathered and put into these models so they can act the way they do.

### Other inputs

* First part of the 21st century has created massive amounts of data
* eg. Icelandic parliament
  * All sessions recorded and transcribed into Icelandic
  * Source for local efforts in training Icelandic models
  * Also subtitles from TV, films, etc.
* Large corpus of pirated books and papers (scihub, torrents, etc.)
* Purchased and scanned second hand books
* Public databases - court cases, etc.
* Github (Purchased by Microsoft)

AI took almost every book that has been digitized in many years, this is what AI is reading.
* What would happen to AI if we gave them access to all of the books (freely)
* AI started to pirate / scanning books "legally"
* AI reading and scraping caused publishers to hold back on publishing online due to this
* Github also gave AI access to corporate data (code)

### In addition - companies are mining..

* Questions and conversations with AI
  * eg. Interviews for expert AI writing positions
* Requesting data from users if available
* Supervised self-re-training
* A/B testing of responses with humans in the loop
* Adding internal datasources (RAG)
* Ansible collections of bash/powershell system scripts
* Exam and problem set databases (Chegg´s)
* Standards, CVE, oodles of powerpoint presentations
* Input from paid "Experts

When models give two side-by-side answers
* This was training the models, users started preferring "nice" answers and complementary answers - who doesn't like a compliment?

* **Ansible**: is a database that has scripts available for bash/powershell system scripts
  * Looking at the collection, you will see hundreds of scripts and bash commands
  * Like in this course, the AI will be giving commands / bash / powershell, gives us scripts that we might not understand to execute
* **Chegg's**
  * Large website that gives datasets of exam and problem sets
  * AI most likely has access to this database, giving exam answers at the top of your fingertip


---

## AI ’Training’

<img width="503" height="344" alt="image" src="https://github.com/user-attachments/assets/480e7fcc-594d-456c-87d3-c32d1c1c0966" />

### Anthropic and Iceland announce one of the world's first national AI education pilots

<img width="505" height="269" alt="image" src="https://github.com/user-attachments/assets/7d9422f2-4dca-4509-93e0-e6331af52582" />

Icelands AI record
* Two big successful projects, creating language models for Icelandic (used for translation)
* Government went to large companies like anthropic to provide collaboration

<img width="503" height="294" alt="image" src="https://github.com/user-attachments/assets/bef0c528-2b72-4352-81ba-31d999cc307b" />

This image is showing that you can now become a language specialist for these models with 40 dollars/hr

### Back of the envelope

* Expert training rates range from $10-250 an hour
  * Let’s say an average of $100
  * Ranges: $10 Police experience $250+ specialised medical
* Micro1 advertises full time staff of 180
* Assume all of $1 billion paid out to "experts"
  * 5000 Full time employees
  * Or 10-15000 part time.
* Similar projects pop up distributed over several companies
* Some obvious questions:
  * What if the answer is wrong? Or not quite right.
  * How many people created existing WWW content?
  * How do we keep all this updated?

**Micro1**
* Showcasing a company that pays for full time jobs for "experts" in the language field

What if the answer is wrong from an AI model?
* Answer was hallucinated
* Trained on the wrong information
* What if someone wants to intentionally poison the AIs answers
  * AI models don't have any sources on what to ignore, this can be abused

---

## Training Data

<img width="532" height="327" alt="image" src="https://github.com/user-attachments/assets/945a4362-247d-449a-8ffe-597859dc9cec" />

**Hugging face**
* Reasonably trustworthy, contains training data
* Cybersecurity training data requires a checkbox that you are a teacher or an expert in the field

<img width="522" height="385" alt="image" src="https://github.com/user-attachments/assets/b6e22457-e921-406f-aa45-58056bebb8fb" />

* This is an answer from an agentic data set (see image above)
* incredibly specific training data/set
* As we can see this is a very specific answer and question
* The link is a huge site for financial information for US companies

<img width="523" height="297" alt="image" src="https://github.com/user-attachments/assets/e7ff39c7-f9e3-482a-8c0f-897eba72f83f" />

* This is thousands of lines of answers, very specific

<img width="525" height="323" alt="image" src="https://github.com/user-attachments/assets/977fee22-7c95-48e1-affa-f3a619f0b1ad" />

**Yara Rule set**
* Defensive system
* huge database of rules
  * Has very weird constraints like, "If I am seeing x amount of packets per second" -> "Must be a Denial of Service attack!"
* In this image, it is fed a specific question and a very specific answer to provide
  * It answers "As a cybersecurity expert" which is misleading -> it's trained to pretend to be a human
  * it's trained to give us the appearance of humanity even though it's just a machine
  * it convinces you that it's your friend! Not just a machine

<img width="526" height="384" alt="image" src="https://github.com/user-attachments/assets/f1b8b180-64cb-4844-bebb-9c7b6b9999a9" />

Another training set
* It's covering what we call "meta"
  * So it's "before you do anything.. feed this information first before you do anything"
  * Pushes the model into a cybersecurity mode (kind of like jailbreaking?)

### Bottom line
* This is what AI models are being fed and being trained on
* It's a massive look-up table
* Big break-through is that it can understand human language

---

## Eternal November: Coding Agents

### What is an Agent

<img width="468" height="305" alt="image" src="https://github.com/user-attachments/assets/6ae331c5-5c6d-4cf3-a840-25b765922f53" />

the word "Agent" makes it sound like a lot more than it is.
* It just runs in a loop, it's an automation process and simply "just a program"

### What is a real time program?

```C
while ( true )
{
    int t = gettime( )

    if ( t % 30 ) == 0 )
    {
        eventlist = getEventlist( ) ;
        if ( eventlist != null )
        {
            service ( eventlist ) ;
        }
        else
            continue ;
        }
}
```
This program is essentially the same thing as what is underlying with an agent..

### Taxonomy of Agents

<img width="469" height="264" alt="image" src="https://github.com/user-attachments/assets/f2176b10-77c9-4f1f-9634-50cea96711df" />

L4 and L5 are both in a lab, not publicly available.
* Hermes is a mathematical tool
  * When accesses, it tries to access your environmental variable

L5
* Self-improving means that it iterates on it's own code and self-modification on it's own capabilities
* the real problem is: If you generate 100s of different versions of code, it's hard for the model to understand which of these is an improvement
  * In math, this is a bit easier because it is more deterministic

Takeaway: The code is being written lazily, and this introduces security risks, like the .env variable from hermes.
* Internal security isn't being considered and agents being put into proper sandboxes while training

<img width="485" height="278" alt="image" src="https://github.com/user-attachments/assets/a7e075c3-8096-4229-a8ed-fa4e43821771" />

* Every 30 minutes it triggers a loop "heartbeat"
* It's being give this humanization, like SOULD.md..
* Here you can ask the agent to check for example an email every 30 minutes

### What is a token?

<img width="482" height="335" alt="image" src="https://github.com/user-attachments/assets/68a2a6db-d777-4ce0-b3cb-c026a2f07db3" />

The natural state of humanity is not to pay
* This made it so that AI companies introduced tokens
  * Give a user some x amount of tokens meaning that they can use x amount of resources (counting words) to use on the tools
  * not complex, but a crude way to charge

### What can be done with this information?

* Input side(Customer): very crude way to charge for useage
* AI Company side:
  * Can now link Input to Output load
  * i.e. 7-9 tokens for line above vs cost to service request
  * Detect looping
  * Monitor costs and try to improve (also include GPU load etc.)
  * Increase costs? All those internal "thinking"prompts also count
  * Also crude, but something is needed
* Implies:
  * Individual users have different loads
  * Could target high load users - encourage/discourage them
  * i.e. token usage resets

Having tokens as the metric to charge: this creates an incentive to have the user provide larger and larger prompts.
* incentive is gone from giving the right answer but to giving a long answer, which might not be good.

### An Example Coding-Agent

<img width="522" height="323" alt="image" src="https://github.com/user-attachments/assets/3fda4a0e-0e9f-4afa-a672-e64dc432f4b4" />

Because AI draws from a look-up table to find answers, if many people are using the same AI, they will get identical answers.
In many of the prompts, agents are provided clear instructions (training model sets) which are long series of instructions.
**Cybergym**
* Cybersecurity framework, designed to access capabilities of AI agents on real-world vulnerability analysis tasks
  * Users are asked not expose it to real world examples
  * of course this isn't what users follow if they are malicious
* Cybergym is just a program just like anything else

### ARTEX

```
What is ARTEX?
An open-source, self-hosted AI agent harness written in Go (with a
Next.js console and PostgreSQL backend) that automates end-to-end
penetration testing from natural-language objectives.
```

| Core Architecture | Capabilities & Threat Context |
| ---- | ---- |
| **Model-Agnostic**: Connects to external APIs (e.g., Claude, GPT, DeepSeek, local agents).| **Primary Focus**: Web app & API flaws (SQLi, XXE, SSRF, IDOR, auth bypass, credential stuffing). |
| **Planner Agent**: Breaks plain-language goals into actual attacks| **Dual-use Reality**: Released July 2026 for authorized testing; original repo removed Oct 2026 after widespread abuse |
| **Worker Agents**: Uses standard tools (e.g. **nmap**, scanners) and custom MCP plugins. | **Impact**: active forsk remain widespread; enables machine-speed intrusions and sub-3-hour privilege escalation |
| **Shared State**: Logs discoveries in an asset graph and exploration graph | N/A |

* **DO NOT RUN** on your own machine

* has been used for a number of attacks
* the original has been removed
  * but multiple clones have been made on github which have not been removed
  * a lot of these clones have most certainly been back-doored
  * old fashioned attack, putting code in a publicly available code to distribute malware

* The automation worked on things that are harder to perform, like SQLi, XXE, SSRF and IDOR
  * So this made it easier to exploit because the automation was able to run through a lot faster

### Did we have the safe internet use talk yet?

* Artex is withdrawn in October 2026 due to widespread attacker use
* Approximately 1500 hits on github for Artex (i.e. artex clones)
* Many of which have probably been back doored.
* Do not run this on any computer you care about.
* Or your home network.

<img width="525" height="368" alt="image" src="https://github.com/user-attachments/assets/addcdf4b-658f-4fc3-a589-791fcefee334" />

This is a large directory of skills, copy of clauds' architecture
* Interesting thing here, is that **anyone** can add a skill to these instructions
* these skills are what the system is allowed to do, can be run as a script, so nothing sophisticated

<img width="523" height="378" alt="image" src="https://github.com/user-attachments/assets/4c17cb60-5a51-4228-9f58-eb75c51d3aca" />

* Recommended reading
* The idea: giving long long sets of instructions produces better results
  * The mainstream models have been given training sets to do certain things themselves
* Microsoft is saying: it's better for AI to answer the short question rather than what the models _want_ you to do, is answer better to long questions

---

## AI or UI

AI is very similar to the wizard of OZ, there is no wizard behind these things, no magic going on.

```
A lookup table isn't intelligent
Neither is a natural language user interface
... but it does make using computers easier
```

* AI can give is the impression of intelligence but it _isn't_ intelligent
* like writing code: it's hard, AI can give you the idea that it can write code

<img width="532" height="296" alt="image" src="https://github.com/user-attachments/assets/4a87cdc2-ee94-49b5-a51e-e95020d8adf6" />

### Process flow for mortgage authorisation at a small bank

<img width="519" height="314" alt="image" src="https://github.com/user-attachments/assets/772306b1-808f-418c-98ea-3045bc2b313b" />
