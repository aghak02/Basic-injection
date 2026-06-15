# Basic Injection - Write-up

### 🎯 Overview
This challenge focuses on one of the most common web vulnerabilities: **SQL Injection (SQLi)**. The goal was to manipulate user inputs to leak sensitive data from the database.

### 🛠 Tools Used
* **Browser Developer Tools:** To inspect network requests and input fields.
* **SQL Injection techniques:** To manipulate database queries.

### 💡 Solution Steps
1. **Exploration:** I accessed the provided challenge link and inspected how the application processes user input. I noticed that the input was directly used in the database query without proper validation.
2. **Exploitation:** By using `UNION SELECT` statements, I was able to bypass the query logic and leak information from the database schema.
3. **Outcome:** After identifying the correct table and column, I successfully retrieved the flag: `CTFlearn{th4t_is_why_you_n33d_to_sanitiz3_inputs}`.

### 🛡 How to Prevent SQL Injection?
To secure applications against SQLi, developers should:
* **Use Prepared Statements (Parameterized Queries):** This ensures that user input is treated as data, not as executable code.
* **Input Sanitization:** Validate and sanitize all user-supplied data before processing it.
* **Least Privilege Principle:** Ensure the database user has the minimum permissions necessary to function.

---
*This write-up is part of my technical documentation series for cybersecurity challenges.*
