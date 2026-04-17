# SQL Injection

## 📌 Description

SQL Injection is a security vulnerability that allows attackers to manipulate database queries by injecting malicious input into application fields.

## 💥 Payload Used

```id="w2k3p1"
1' OR '1'='1
```

## ⚙️ Steps

1. Navigate to the SQL Injection module in DVWA
2. Enter the payload into the input field
3. Submit the request

## 🎯 Result

The application returned all user records from the database without proper authentication.

## 📸 Proof of Concept

### Input Payload

![SQL Injection Input](../screenshots/sql-injection-input.png)

### Output Result

![SQL Injection Output](../screenshots/sql-injection-output.png)

## 🧠 Impact

This vulnerability allows attackers to:

* Bypass authentication mechanisms
* Access sensitive data (e.g., usernames and passwords)
* Potentially modify or delete database records

## 🔒 Mitigation

* Use prepared statements (parameterized queries)
* Validate and sanitize all user inputs
* Apply least privilege principles on database access
* Implement proper input filtering

## 🚀 Key Takeaway

Improper input handling in database queries can lead to unauthorized data access, making SQL Injection one of the most critical web vulnerabilities.
