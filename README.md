# 🚀 ReqRes API Automation Testing (Postman)

This project contains automated API test cases for the ReqRes / App Users API using **Postman Collection Runner**. It validates authentication, user management, and negative scenarios with structured test scripts.

## Requirements:
Base URL: https://reqres.in/api
- Login with registered credentials — capture authToken
- GET user by userId — verify name & email match
- PUT Updated profile — verify updatedAt timestamp
- PATCH single field — verify only that field changed
- Execute bad requests using stored data — assert 4xx errors
---

## 📌 Project Overview

The collection covers:

- User Login API
- Token-based Authentication
- User Verification
- Fetch User Profile
- Update & Partial Update User
- Negative Test Scenarios (Unauthorized, Invalid Requests)

---

## 🧰 Tools & Technologies

- Postman
- JavaScript (Postman Test Scripts)
- REST API
- ReqRes / App Users API
- Bearer Token Authentication

---

## 📁 Collection Structure
ReqRes Collection
│
├── login
├── loginWithMissingEmail (Negative Test)
├── userVerify (Token Generation)
├── appUsers (Get User Profile)
├── UnauthorizedAppUsers (Negative Test)
├── userId (Get User by ID)
├── InvalidUserId (Negative Test)
├── update (PUT Request)
├── invalidUpdate (Negative Test)
├── partialUpdate (PATCH Request)


---

## 🔐 Authentication Flow
│
1. Run **login** request
2. Token is generated from **userVerify**
3. Token is stored in Collection Variable:
4. Token is used in Bearer Authentication for protected endpoints

---

## ⚙️ Environment Variables

| Variable | Description |
|----------|------------|
| baseUrl  | API base URL (`https://reqres.in/api`) |
| email    | Test email (optional) |
| token    | Bearer token for authentication |

---

## 🧪 Test Scenarios Covered

### ✅ Positive Tests
- Successful login
- Token generation & verification
- Fetch user details
- Update user (PUT)
- Partial update (PATCH)

### ❌ Negative Tests
- Missing email → 400 validation error
- Unauthorized access → 401 error
- Invalid user ID → 404 error
- Invalid update endpoint → 404 error

---

## 🧾 Sample Test Assertion

```javascript
pm.test("Status code is 200", function () {
 pm.response.to.have.status(200);
});

const response = pm.response.json();

pm.test("Token exists", function () {
 pm.expect(response.token).to.exist;
});

▶️ How to Run
- Option 1: Postman GUI
- Import the collection JSON file
- Set environment variables
- Run using Collection Runner
- Option 2: Newman (CLI)
- newman run ReqRes.postman_collection.json

📊 Reports (Optional)
You can generate HTML reports using Newman:
newman run ReqRes.postman_collection.json -r html

📌 Key Features
- Token-based authentication handling
- Collection variable usage
- Positive + negative test coverage
- API contract validation
- Automated assertions using JavaScript

👨‍💻 Author
Mahbubul Islam
SQA Engineer | API & UI Automation Enthusiast
