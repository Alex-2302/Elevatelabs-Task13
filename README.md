# Secure API Testing & Authorization Validation

###  Objective
To test REST APIs for common security misconfigurations including authentication flaws, authorization issues, input validation weaknesses, and lack of rate limiting.

---

## Tools Used
- Postman
- Public Demo API: JSONPlaceholder
- GitHub for documentation

---

## Target API
Base URL:
https://jsonplaceholder.typicode.com

---

##  Testing Methodology

### 1 REST API Understanding
Tested GET and POST methods to understand resource access and creation.

### 2 Authentication Testing
Observed that the demo API does not require authentication.

### 3 Authorization Testing (BOLA)
Modified resource identifiers:
- `/users/1`
- `/users/2`
- `/users/999`

Observed unrestricted access to objects.

### 4 Input Validation Testing
Sent malformed input including script injection payload:
```json
{
  "name": "<script>alert(1)</script>",
  "email": "bademail"
}
```
### 5 Rate Limiting Testing

Performed multiple rapid requests.
No rate limiting observed (no 429 response).

### 6 HTTP Response Code Analysis

| Action        | Response Code     |
|--------------|------------------|
| GET users    | 200 OK           |
| GET user     | 200 OK           |
| POST create  | 201 Created      |
| Invalid ID   | 404 Not Found    |
