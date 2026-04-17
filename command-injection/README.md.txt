# Command Injection

## 📌 Description

Command Injection is a security vulnerability that allows an attacker to execute arbitrary operating system commands on the server by manipulating user input.

## 💥 Payload Used

```
127.0.0.1 && whoami
```

## ⚙️ Steps

1. Navigate to the Command Injection module in DVWA
2. Enter the payload into the input field
3. Submit the request

## 🎯 Result

The application successfully executed the injected command and returned the system user information.

## 📸 Proof of Concept

![Command Injection Output](../screenshots/command-injection-output.png)

## 🧠 Impact

This vulnerability allows attackers to execute system-level commands, which can lead to:

* Unauthorized access to the server
* Data leakage
* Full system compromise

## 🔒 Mitigation

* Avoid using direct system command execution
* Validate and sanitize all user inputs
* Use secure APIs instead of system calls
* Implement proper input filtering and allowlisting

## 🚀 Key Takeaway

Improper handling of user input can allow attackers to interact directly with the underlying operating system, making Command Injection a critical security risk.
