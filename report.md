
# API Security Testing Report

## 1. Introduction
This report documents security testing performed on a public REST API using Postman.

## 2. Scope
API tested:
https://jsonplaceholder.typicode.com

## 3. Tools Used
- Postman
- Browser Developer Tools

## 4. Test Cases

### Test Case 1 – GET Users
Endpoint:
/users

Method:
GET

Result:
200 OK

Observation:
Data accessible without authentication.

---

### Test Case 2 – Object ID Manipulation
Endpoint:
/users/1
/users/2

Result:
200 OK

Observation:
Object-level access not restricted.

---

### Test Case 3 – Create User (POST)
Endpoint:
/users

Payload:
{
  "name": "Hacker",
  "email": "test@test.com"
}

Result:
201 Created

Observation:
No authentication required.

---

### Test Case 4 – Malformed Input
Payload:
{
  "name": "<script>alert(1)</script>",
  "email": "bademail"
}

Result:
201 Created

Observation:
No strict validation enforced.

---

### Test Case 5 – Rate Limiting
Multiple rapid GET requests performed.

Result:
200 OK consistently.

Observation:
No rate limiting observed.

---

## 5. Conclusion
The API demonstrates common security weaknesses typical of demo APIs. In real-world environments, these issues could lead to data exposure, abuse, and injection attacks.
