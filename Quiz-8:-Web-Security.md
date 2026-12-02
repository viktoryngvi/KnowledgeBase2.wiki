# Quiz 8:

1. A developer creates a registration form using HTML tags <input type="email">, <input type="password"> and a JavaScript function that checks if the password is at least 12 characters long. Why are these measures insufficient for security?
```
An attacker can bypass the browser and send raw HTTP requests directly to the server.
```
2. Which of the following components are considered part of a web application's "Attack Surface"? (Select all that apply)
```
* The hidden ?debug=true parameter that the developer forgot to remove.
* A third-party JavaScript library used to display charts (e.g., Chart.js).
* The HTTP User-Agent header sent by the browser.
* The API endpoint /api/v1/deleteAccount that has no UI button linked to it.
```

3. You are reviewing a colleague's code. They attempt to prevent SQL Injection by writing a function that deletes the characters ' (single quote) and ; (semicolon) from all user input. How would you evaluate this approach?
```
It is insecure; attackers can often use other characters or encodings to bypass "blacklists."
```

4. In the context of an SQL Injection attack, what is the primary function of the payload ' OR '1'='1?
```
To alter the logic of the SQL statement so the WHERE clause always evaluates to true.
```

5. An attacker successfully exploits a Cross-Site Scripting (XSS) vulnerability on a banking website. What is the most likely immediate consequence?
```
The attacker's script executes in the victim's browser, allowing them to hijack the victim's session.
```

6. Which of the following mechanisms help mitigate the risk of XSS? (Select all that apply)
```
* Setting the HttpOnly flag on session cookies.
* Implementing a Content Security Policy (CSP).
* Context-aware Output Encoding (converting < to &lt;).
```

7. You log into a web application and notice the URL is site.com/profile?user_id=450. You change the number to 451 and suddenly see another user's private email and address. What specific vulnerability have you discovered?
```
Insecure Direct Object Reference (IDOR)
```

8. In the authorisation-code flow, which of these travel through the browser rather than over the back channel between the application and the provider?
```
* The authorisation code, in the query string of the redirect.
* The state value the client issued earlier, returned with the code.
```

9. An API endpoint takes `PUT /api/users/42` and binds the whole JSON body to the user record. A client sends `{"email":"a@b.c","role":"admin"}`, and the reply shows `"role":"admin"`. What went wrong?
```
Mass assignment: the framework wrote fields the client was never meant to set.
```

10. You have updated every library listed in your project's configuration file to the latest secure version. However, a security scan still blocks your deployment, citing a critical vulnerability in a library you did not install and does not appear in your configuration file. What is the most likely explanation?
```
It is a Transitive Dependency (a dependency of one of your dependencies) buried deep in the tree.
```