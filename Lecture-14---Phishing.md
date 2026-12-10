# Lecture 14 AI & Phishing

## Outline
| Outline | Outline Truth |
| :--- | :--- |
| [Using Machine Learning (ML) for Phishing Website Detection (PWD)](#using-machine-learning-ml-for-phishing-website-detection-pwd) | Show you how to break ML-based systems |
| ["Trivially” evading ML-based Phishing Website Detectors](#trivially-evading-ml-based-phishing-website-detectors) | Show you how operational ML-based systems fail |
| [Using ML to evade ML-based Phishing Website Detectors](#using-ml-to-evade-ml-based-phishing-website-detectors) | Show you how “easy” it is to cause harm by exploiting ML methods |
| [The viewpoint of human users in the above](#the-viewpoint-of-human-users-in-the-above) | Show you (a glimpse of) the human factor in ML&Cybersecurity |

Teacher provided link: [Teacher link (maybe don't click)?](https://giovanniapruzzese.com/)

**Two goals**
* Inspire us (to do/consider doing research in this domain)
* Entertain us (research should be fun)

---

## Using Machine Learning (ML) for Phishing Website Detection (PWD)

### Current Landscape of Phishing

* Phishing attacks are continuously increasing
* Most detection methods still rely on blacklists of malicious URLs

**Graph breakdown of phishing and malware sites**
* Raw number of phishing attacks is constantly increasing

<img width="625" height="307" alt="image" src="https://github.com/user-attachments/assets/99dd4bda-eca3-4f94-a1de-76685bdd2ad2" />

* Showing the constant increase and it doesn't seem to be stopping

<img width="626" height="298" alt="image" src="https://github.com/user-
attachments/assets/a23ce8d5-f974-4808-8167-15b98873ff81" />

* Counter to phishing is to maintain a blocklist
  * List of URLs that are known to be malicious
  * if someone lands on a blocklisted website, they would not be able to land on the blocked website, it would be **blocked**.
  * **problem** a blocklist must be maintained, someone or something must constantly maintain the blocklist, otherwise it wouldn't work in the longterm

### Up-to-date list of phishing URLs: PhishTank
URL to the website [PhishTank](www.phishtank.org)

<img width="652" height="390" alt="image" src="https://github.com/user-attachments/assets/494f2bbc-8398-4a7b-a135-b8b81e3cd5d8" />

* Phishtank, very well known repository domain for phishing websites
  * well maintained
  * For every entry in the list, there is an ID and a timestamp and who submitted it
  * Shows whether it's a valid entry or not (VALID PHISH) or Uknown
  * these blocklists are maintained thanks to machine learning not users
    * experts build crawlers that navigate the web by creating random strings of URLs and attempts to visit them, once they stumble on a website, they use heuristics to determine if the website is a phishing website or not
    * Some rules / training process determine the legitimacy of a website
    * Someone must then verify that the machine algorithm was correct and verify that it's indeed fishing
    * verification is important: If a website is wrongfully blocked, it would block all traffic to the website


### Current Landscape of Phishing - Countermeasures (ML)
* Current phishing websites can be done via _data-driven methods_
* such methods also include **Machine Learning techniques**:

<img width="312" height="178" alt="image" src="https://github.com/user-attachments/assets/ac3860a9-9461-4cde-927f-78ff36422244" />

* Machine Learning-based Phishing Website Detectors (ML-PWD) are very effective
  * Even popular products and web-browser (e.g., Google Chrome) use them

* The way machine learning works here:
  * There are boundaries defined by a machine learning model
  * During the process it defines the threshold / boundaries
  * once the machine has got some degree of performance it carries out the task that it was designed to do
  * they are trained to see a lot of phishing websites / benign website to decide what is good and what is bad

* Google chrome implements some form of blocking for potentially malicious websites, but its not very effective

### Phishing Website Detection (via ML)
* The detection of a phishing webpage can entail the analysis of various elements, e.g.:
  * The URL of the webpage (e.g., long URLs are more likely suspicious)
  * The HTML (e.g., phishing webpages have many elements hosted under a different domain)
  * The ‘reputation’ of a webpage (e.g., a webpage whose domain has been active for a long time, or that is indexed in Google, is likely benign)
  * The visual representation (through reference-based detectors) 

* These analyses can be done via ML-based classifiers [4,5]
  * To apply ML for phishing website detection, we typically need to “preprocess” the webpage and extract the “feature representation” that will be analysed by the (trained) ML

<img width="614" height="200" alt="image" src="https://github.com/user-attachments/assets/138c6da3-9c48-4dfd-ae08-baac4491102f" />

* Long URLs, are more likely suspicious
* HTML the underlying code can help determine the intent of the website
   * why HTML: Because often enough phishing website that have a high ratio of external to internal elements is a good indicator of a phishing website
* reputation of a webpage (how old is it and how long has it been active)?
* visual representation:
  * When a variety of features have a certain distribution / certain values
  * then the machine learning can use it's knowledge to claim whether the website was malicious or benign

### Do feature-based detectors work? (evidence from ACSAC'22)
It is possible to develop good ML-based detectors by analysing various types of “features” (URL-
based, HTML-based, or a combination thereof) and by using diverse types of ML algorithms,
such as random forests (RF), logistic regression (LR), or convolutional neural networks (CN)

<img width="505" height="322" alt="image" src="https://github.com/user-attachments/assets/4ab5f31a-8026-4fc9-9c6f-389c2ff2124b" />

* You can use a variety of machine learning methods
  * What we can see in the table is how models are performing with tpr (true positive) and fpr (false positive)

* If these are working so well, why are they not working live and all the time?
  * **Limitation**: extremely high consumption of resources
  * They are extremely expensive to use
  * the model doesn't see a "webpage" but instead it sees some numbers
  * for example: breaking down the URL, looking at the domain, subdomain and then they perform a query asking how long the website has been up (age of the domain)
  * looks at the source of the images, how many images are in place
  * By combining all of these factors you can quite accurately assess whether the website is legit or not
  * We don't want the browser to wait to tell you whether the website is benign or not, we want it to be instantaneous, as such the crawler needs to be fast


### Phishing Website Detection: Reference Based (visual similarity)

* Some detectors leverage the intuition that most phishing webpages try to mimic well-
known brands, but they are hosted under a different domain (e.g., [6,7])
* These reference based detectors can provide some protection against phishing
websites that target a restricted set of brands (e.g., PayPal, Amazon, Google).

<img width="544" height="133" alt="image" src="https://github.com/user-attachments/assets/b2d05806-cee2-4fb9-94cd-cc7e69c1bc5e" />

* First, they see if a webpage is visually similar to a webpage of well-known brands.
  * E.g., is this webpage similar to any webpage of PayPal, Amazon, or Google? ‒ (If a match is NOT found, then the webpage is treated as benign (to avoid triggering false positives)

* Then, if a match is found, then the detector checks if the given webpage is hosted under the same domain of the well-known brand
  * E.g., is this webpage which is similar to PayPal also hosted under the same domain as Paypal?

* If yes, then the webpage is benign (i.e, it is Paypal). If not, then the webpage is
phishing (i.e., it is a phishing webpage that is trying to mimic PayPal)

How do these work?
* A distinction between this detector vs. others (who discriminate if a website is benign or malicious) this tool determines if a webpage is similar to a known phishing webpage or like paypal for example, then it decides: it should be blocked!
* it achieves this by:
  * these detectors capture the visual representation (like taking a screenshot)
  * compare the screenshot against well-known webpages
  * there may be a dozen different screenshots that all together represent the identity of the well-known webpgae
  * if a match is found, there is a second step:
    * There is a domain check, but only **one**
    * It then compares the screenshot against the domain to see if they are the same, if it doesn't match, then it is a phishing website trying to imitade the well-known webpage
* The logo approach has a much better affect than the screenshot approach, because it's faster and more accurate

**Limitation of these detectors**
* There is not much of an interest from companies to be protected from phishing websites from these types of detectors
* by utilising these detectors and being added to a list of brands
* companies may not be aware of these tools / methods
* the customers do not know that they are being protected, the cybersecurity company creates their own list
  * Companies don't get to choose to be included in a list of well-known brands

### Do logo-based detectors work? (empirical evidence from ESORICS'23)

* These systems work very well when the “visual similarity” is carried out from a **logo perspective.**
* To make the procedure faster, the similarity is computed by means of discriminators reliant on deep learning models.

<img width="593" height="306" alt="image" src="https://github.com/user-attachments/assets/cdcccee8-f4b6-41fe-8e17-bf0f41401890" />

* The logo-based detector is extremely fast and works well
* this method only works on a website in the reference list
* if a new website pops up, it wouldn't be considered in the reference list and wouldn't be considered
  * so a phishing attack on a new brand / company would by-pass this detector
* **trade-off**: with an extremely big reference list, this approach would be impractical, so the list can't be too big

**Limitation**: These systems only work on websites in the "reference" list

---

## "Trivially” evading ML-based Phishing Website Detectors
```
A deep look at feature-based PWD
```
### Feature-based PWD
* But what are the features that can be used to discriminate between benign and phishing websites?

* 10 year old method proposed by Mohammad et al:
[Assessment of features related to phishing websites](https://www.semanticscholar.org/paper/An-assessment-of-features-related-to-phishing-using-Mohammad-Thabtah/0c0ff58063f4e078714ea74f112bc709ba9fed06)

* The attached document shows the machine learning datasets
* the data that the ML sees is a feature vector like: -1,1,1,-1,1,1,1...
* they are trained to see a lot of these feature vectors with labels (benign, malicious)
* some features like (1,1,-1) might be a feature signalling a malicious website
* Some attack vectors could be like: 
  * if you see an IP address => might be malicious
  * HTTPS is it used or not?
  * somethings are deprecated like pagetank

* In one of the teachers' papers they have implemented the feature-extractor that enables one to derive a (similar) feature set by receiving a webpage as input.
  * When such features are used to develop some ML models, and such models are used to detect 'recent' webpages (collected in 2019), the performance was very high

<img width="352" height="266" alt="image" src="https://github.com/user-attachments/assets/04ff0b6e-af28-42dd-9bcb-17752d3566a7" />

* From the table, run by Giovanni during his PHD studies
* using dataset from 2019, the performance showed to be very high, good true positive rate and low false positive rate

### Takeaway from this part
* there are various ways that phishing detectors can be used
* nothing is omnipotent
* this is where we are right now, with the current detectors

---

## Using ML to evade ML-based Phishing Website Detectors

### Phishing in a nutshell
* Phishing websites are taken down quickly
  * the moment they are reported in a blocklist, they become useless
**Most phishing attacks end up in failure**

* Phishing webpages are very short lived
* once a webpage is on the blocklist => they are done

* Phishers are well aware of this fact.. but they (clearly) keep doing it
  * Hence, they "have to" evade detection mechanisms..
  * (and, as a result, we need to keep improving our systems)
  * **..but they cannot invest "a lot of resources** for every new phishing website**

* Phishers do not worry about passing detectors
* whatever evasive techniques that they want, it must be **cheap** and be able to be deployed at scale

* Even when a user lands on a phishing website, the attack is not complete yet
* The must still click on the button / submit the credentials
**Mere "evasion" of a detector is not enough (for an attacker)**

* The goal of an attacker
  * Fool a detector
  * fool a user by imitating and getting them to enter their details (usern/psw) or credit card details
  * many websites that put too much steam into evading phishing detectors ignore the human factor

* Phishing "evasion" is a two-step process:
  * the website must bypass the detector (a "machine"), and
  * the website must be able to mislead the human user

### Evidence from the real world
* The deep-learning powered detector used by a **cybersecurity company** was not able to detect webpages that looked like these ones:

<img width="569" height="328" alt="image" src="https://github.com/user-attachments/assets/1a34e896-5923-468f-b05f-fcdd1989600e" />

* These are all real-world examples where a website managed to bypass the detectors
* it bypassed the visual similarity approach (especially the logo)
* Why did they bypass?
  * These detectors work well, but they are not perfect
  * There are clearly some artifacts as can be seen in the images, some bits missing, blurry and split logos
* **Phishers are aware**, they may try to do small things, not necessarily perceptible by humans to bypass detectors

### Evading "feature-based" detectors - original example

<img width="480" height="377" alt="image" src="https://github.com/user-attachments/assets/db6e97c1-532c-4289-ac58-17973920d1a2" />

* Let's think about feature-based detectors, are there ways to bypass them?
  * Image example is a true example from 2020/21
* clearly trying to imitate AT&T

### Evading "feature-based" detectors - changing the URL

<img width="648" height="60" alt="image" src="https://github.com/user-attachments/assets/405453e6-d9e5-4683-bff8-29871a5ece4f" />

* This is one of the approaches that is used to dupe the feature-based detectors
* manipulate the URL so that they aren't triggered by the detectors

### Evading "feature-based" detectors - changing the HTML

<img width="648" height="273" alt="image" src="https://github.com/user-attachments/assets/09706fc3-acb7-408c-8228-b7f4f9c6faa3" />

* The attacker freely controls the phishing pages
  * So they can manipulate the URL
* you can create pointers in the HTML that point to resources that can not be seen by a human (making things invisible) like invisible links

### Evading "feature-based" detectors - changing URL+HTML

<img width="650" height="354" alt="image" src="https://github.com/user-attachments/assets/d1398977-5d00-40c2-99a8-5ef8453515e6" />

* Of course, both the html and url can be changed in combination
* these are both very easy to manipulate

### Demonstration: Competition-grade ML-PWD
[spacephish](https://spacephish.github.io/)

<img width="383" height="360" alt="image" src="https://github.com/user-attachments/assets/140072cc-e365-4197-837f-7d73eddcdf89" />

### Evading "Logo-based" Phishing Website detectors

<img width="635" height="378" alt="image" src="https://github.com/user-attachments/assets/dde5c7d2-1367-4b6d-b5ec-4595cf1b2038" />

* Like in the previous example, you can play around with logos, making them blurry or removing some artifacts to dupe the logo detector
* Recall that the logo check is comparing with logos in known brands lists
* if the logo is not within the protected brands list, the website is flagged as benign (no valid match)
* to exploit the property, the attacker needs to manipulate the logo discriminator by giving it something that won't bounce back with a known brand

### Attack: adversarial logos

**Intuition**: create an adverserial logo that is (i) minially altered w.r.t. its original varian; and that (ii) misleds the logo discriminator.

1. Knowledge:
  * the attacker expects the detector to have the “phished” brand(s) in the protected set (and that its logos are inspected)
2. Capabilities:
  * the attacker can observe the decision of the detector
  * the attacker can manipulate their phishing webpages
3. Strategy: Manipulate the logo so that the discriminator has a lower
confidence → the detector will default to a “unknown webpage”

### Attack Method (adversarial logos)

<img width="552" height="306" alt="image" src="https://github.com/user-attachments/assets/a35ae71d-d3ef-4643-ba36-764ca63bd1e6" />

* Here a noise has been added to the image, so the detector won't say "this is spotify!"

### Results (do our adversarial logos fool the discriminators?)

<img width="635" height="277" alt="image" src="https://github.com/user-attachments/assets/08464c17-8389-41fe-a373-f928796a547d" />

Here they tried to deceive the logo discriminator
* applied noise to the logo, to see if it was evading
* also went one step-furter
  * created adversarial logos, by using an end-to-end evaluation
  * instead of adding noise to the logo, the used the diffusion models to create a new variant of the logo
  * they used machine learning techniques offensively to cause harm (for scientific purposes)
  * the idea was not to have the logo indistinguishable, but manipulate the user
    * the user doesn't know everything about the logo, even though there are some things different, with lookalike images, the human may not even know!
    * Look at these photos (manipulating the font, logo, colors):

<img width="634" height="291" alt="image" src="https://github.com/user-attachments/assets/cb92d665-2122-4e13-9e89-d5abb8f4a9d4" />

* Would a user even spot the difference? Do they know the logos well enough?

Takeaways:
1. When the attacker and defender use the same model, the attack is ~100% effective
2. ViT is the “more robust” detector! (if the attacker is blind) 

### Effectiveness of LogoMorph – empirical results

<img width="631" height="374" alt="image" src="https://github.com/user-attachments/assets/46aab494-f324-4db8-add1-6d36e294b672" />

The results were good enough and shocker: the systems can be evaded!

---

## The viewpoint of human users in the above

### What about humans?

* Phishing and phishing detection is a **two step process**
1. avoid phishing detection
2. trick the human

### Gap: Technical papers
* Most research papers showcase how websites detected the detectors
* but they rarely test if the human is actually fooled by employing your attack
* there are not **no** papers that don't think about the user aspect
  * but they are asking the wrong questions like "hey user, is this phishing or not?"
  * But also, by focusing on the human aspect, they lack the detector aspect

### What should be done?
* Combine "technical" work with "user studies"
* The idea: avoid the detectors, create similar logos and see if humans are actually able to spot the difference
  * conduct true-user studies

This webpage actually passed the detectors:

<img width="643" height="361" alt="image" src="https://github.com/user-attachments/assets/1c3d793a-e7b2-4399-b94d-b08e2d033cb6" />

* but were humans able to recognize that this was actually phishing?

<img width="415" height="134" alt="image" src="https://github.com/user-attachments/assets/1f654e67-4dac-45e6-8175-842e6dcbdc27" />

* 59% recognized it was phishing for the adversarial study
* 45% for the bseline
* users that took part in the adversarial study rarely said that they actually spotted the difference
  * When conducting the study, they did "priming" so users were aware that the study was on phishing websites
  * when you actually ask someone "is this phishing"? Users become selective and extremely skeptical

**Takeaway**: Despite users recognizing adversarial phishing webpages slightly better than the original ones, it remains difficult for users to recognize adversarial phishing pages acuurately (TPR=0.59). Also most of the provided explanations are not related to our LogoMorph attack.

**Another interesting thing (delayed rendering)**
* When are the image screenshots actually taken for the logo comparison?
  * This can actually be very powerful to abuse, by slowly loading images the screenshot might not capture the full logo and would bypass the detector
* Two methods tested
  1. curtain effect (loading slowly downards)
  2. pixelation (from very pixelated to clearly visible)

<img width="574" height="115" alt="image" src="https://github.com/user-attachments/assets/5dad238f-b72c-4c60-a2aa-d7ab564f85ac" />

* This was found to be **very effective**.
* Render time matters a lot, if a webpage is rendering extremely slow, humans start to become suspicious

### What about counter measures?
* You must always consider the trade-off, whatever you implemented, must be tested, deployed and maintained
* How could you defeat these types of attacks?
  * The visual representation for example could be captured after 10 seconds, instead of doing it immediately
    * This works in theory: but the attacker could have changed the website in the meantime
  * You wouldn't be able to do this in real-time
* typical counter measured are not developed unless they are extremely cheap to make
