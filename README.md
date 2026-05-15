# API Automation Testing - ReqRes:

This project contains API automation tests for the ReqRes API using Postman Collection and Newman CLI runner.

## Base API:
https://reqres.in/api

---

## Project Structure:
API-Automation/
│
├── collection/
│ └── ReqRes.postman_collection.json
│
├── reports/
│
└── README.md

---

## Tools Used:

- Postman
- Newman (CLI Runner)
- Node.js
- Git & GitHub

---

## Test Coverage:

This automation suite covers:

- User Login API
- Create User API
- Get Single User API
- Update User API (PUT/PATCH)
- Negative Test Cases

---

## How to Run This Project:

### Install Newman globally

```bash
npm install -g newman
newman run collection/ReqRes.postman_collection.json

## Author
Mahbubul Islam
