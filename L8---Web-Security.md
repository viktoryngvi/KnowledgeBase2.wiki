## What is **Cross-Site Request Forgery (CSRF)?**
**Cross-site Request Forgery (CSRF)** is a web security attack that tricks a user's browser into performing an unwanted action on a website where the user is already authenticated.

**Key point**:
```
The attacker does not steal the user's credentials. 
Instead, they abuse the fact that the user is already authenticated.
```

**Example**:\
Alice logs into here bank: ```https://mybank.com```.\
The bank uses a session cookie: ```Cookie: sessionID=ABC123```.\
Alice then visits a malicious website controlled by an attacker.\
The attack includes the following hidden HTML:
```html
<form action="https://mybank.com/transfer" method="POST">
    <input type="hidden" name="amount" value="1000">
    <input type="hidden" name="account" value="attacker_account">
</form>

<script>
document.forms[0].submit();
</script>
```
When Alice's browser loads this page:
1. The form automatically submits.
2. the browser sends Alice's bank session cookie.
3. The bank sees a valid authentication request.
4. The money is transferred.

From the bank's perspective, it looks like Alice performed the action.

### How does it differ from XSS

Comparison side-by-side in a table:
| **CSRF** | **XSS** |
| ---- | ---- |
| Tricks a user into sending a request | Injects malicious code into a web page |
| Exploits trust that a website has in a user | Exploits trust that a user has in a website |
| usually does not require reading data | often used to steal data or session cookies |
| uses the victims authenticated session | Exclude attacker-controlled JavaScript |

**Quick Reference**:
CSRF = "Make the victim perform an action"
XSS = "Run the attacker's code in the victim's browser."

### how is it mitigated
#### 1. **CSRF Tokens (Most Common)**
When the server generates a random value and embeds it in forms:
```html
<input type="hidden" name="csrf_token"
       value="8b70e2c9f4a1">
```
When the request is submitted:
  1. The browser sends the token.
  2. The server verifies it. 
  3. If the token is missing or incorrect, the request is rejected.

Because the attacker cannot read the legitimate page, they cannot obtain the valid form.

#### 2. SameSite Cookies
Modern browser support:
```html
Set-Cookie: sessionID=ABC123; SameSite=Strict
```
or
```html
Set-Cookie: sessionID=ABC123; SameSite=Lax
```
This prevents cookies from being sent in many cross-site situations, reducing CSRF.

#### 3. Re-Authentication
For sensitive operations
* Require the user to re-enter their password
* Required MFA (Multi-Factor Authentication).

#### 4. Checking Origin and Referer Headers
The server can verify where a request originated:
```html
Origin: https://mybank.com
```
if the request comes from another site:
```
Origin: https://evil.com
```
The server rejects it.

### where does it appear in the OWASP Top 10?
CSRF (CWE-352) falls under A01:2025 Broken Access Control.

---

## What is **Server-Side Request Forgery (SSRF)?** 

**Server-Side Request Forgery (SSRF)** occurs when an attacker can trick a server into making HTTP (or other protocol) requests to unintended destinations.

Unlike CSRF, where the **victim's browser** sends the request, in SSRF the **vulnerable server** sends the request.

Simple defintion
```
SSRF is a vulnerability that allows an attacker to induce a server-side application to make a request to arbitrary resources chosen by the attacker
```

#### How SSRF Works
Imagine a web application that fetches images from a URL provided by a user:
```html
https://website.com/fetch?url=https://example.com/image.jpg
```
The application might perform
```python
requests.get(user_supplied_url)
```
if input validation is missing, an attacker can supply:
```
http://localhost/admin
```
instead of
```
https://example.com/image.jpg
```
The server then requests
```
http://localhost/admin
```
On behalf of the attacker\
The attack cannot normally access localhost remotely, but the server can.

### What are the potential risks?
#### 1. Accessing Internal Systems
Accessing domains that are normally inaccessible from the internet, like ```http://localhost/admin```or ```http://10.0.0.8/admin```.
With SSRF:\
```
Attacker -> Vulnerable Server -> Internal Application 
```

#### 2. Internal Network Scanning
Attacker can discover:
```
10.0.0.1
10.0.0.2
10.0.0.3
...
```
By observing:
* Response times
* Error messages
* Status codes
This turns the server into a network reconnaissance tool.

#### 3. Cloud Metadata Theft
One of the most famous SSRF impacts.\
Many cloud providers expose metadata services:\
Example **AWS**\
```
http://169.254.169.254/latest/meta-data/
```
If an attacker reaches these endpoints through SSRF, they can get:
* Access tokens
* instance information
* project configuration

This has been the root cause of server high-profile cloud breaches.

### What are mitigation means for it? 
#### 1. Allowlist URLs
Instead of allowing any URL:
```
Fetch from any website
```
Do
```
Only fetch from:
images.company.com
cdn.company.com
partner-api.com
```
Example:
```Python
allowed_hosts = [
    "cdn.company.com",
    "images.company.com"
]
```

#### 2. Block Internal Addresses
Reject requests to:
```
127.0.0.1
localhost
10.0.0.0/8
172.16.0.0/12
192.168.0.0/16
169.254.169.254
```
And IPv6 equivalents!

#### 3. Restrict Outbound Connections
Use:
* Firewalls
* Security groups
* Network ACLs


### Where does it appear in the OWASP Top 10?

**A10:2021 - Server-Side Request Forgery (SSRF)**
This was significant because SSRF was elevated into its own category due to:
* Increasing prevalence
* numerous cloud related breachers
* high impact despite relatively low occurrence frequency

The category description focuses on applications that fetch remote resources without properly validating user-supplied URLs.

---

## Research **Insecure Deserialization** (part of OWASP category A08: Software or Data Integrity Failures). 

**Insecure Deserialisation**:\
Insecure Deserialisation occurs when an application deserialises untrusted data without verifying its integrity or contents.

**Typical Example: Serialized Cookie**\
Imagine a website stores user state in a cookie:
```
Cookie:
user=rO0ABXNyAARVc2Vy...
```
The server later performs
```Java
User user = deserialize(cookieValue);
```
The developer assumes only legitimate objects will ever be processed.\
An attacker intercepts the cookie using:\
* Burp Suite
* Browser developer tools
* A proxy
And modifies it!


### If an attacker modifies a serialized object (e.g., in a cookie) how can this lead to Remote Code Execution (RCE) upon deserialization?

Key insight:\
During deserialization, code often executes automatically.\
Developers often think:\
```
Deserialize = Recreate Data
```
But in many frameworks:\
```
Deserialize = Create Objects + Execute Methods
```
This is where attackers gain leverage