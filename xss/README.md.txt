# Cross-Site Scripting (XSS)

## 📌 Description

Cross-Site Scripting (XSS) is a security vulnerability that allows attackers to inject malicious scripts into web pages, which are then executed in the browsers of other users.

## 💥 Payload Used

```id="xsscode1"
<script>alert('XSS')</script>
```

## ⚙️ Steps

1. Navigate to the XSS module in DVWA
2. Enter the payload into the input field
3. Submit the request

## 🎯 Result

The injected JavaScript was successfully executed in the browser, displaying an alert popup.

## 📸 Proof of Concept

![XSS Result](../screenshots/xss-output.png)

## 🧠 Impact

This vulnerability allows attackers to:

* Execute malicious JavaScript in the victim’s browser
* Steal cookies and session data
* Hijack user sessions
* Perform actions on behalf of the user

## 🔒 Mitigation

* Encode output data before rendering
* Validate and sanitize user inputs
* Implement Content Security Policy (CSP)
* Use secure frameworks that prevent script injection

## 🚀 Key Takeaway

Failure to properly handle user input in web applications can lead to client-side attacks, allowing attackers to compromise user data and sessions.
