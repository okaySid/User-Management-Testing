# User Management System – Manual & API Testing Project

## 📌 Project Overview
This project demonstrates end-to-end testing of a **User Management System** using **Manual Testing** and **API Testing**.  
The goal is to validate user-related functionalities at both UI (functional) and backend (API) levels.

The project follows **real industry testing practices** including test planning, test case design, defect reporting, and API validation using Postman.

---

## 🎯 Objectives
- Validate user registration, login, update, retrieval, and deletion
- Perform functional testing using manual test cases
- Validate backend REST APIs using Postman
- Ensure UI actions are correctly reflected at the API level
- Create complete test documentation as used in real projects

---

## 🧪 Scope of Testing

### In Scope
- User Registration
- User Login
- Get User Details
- Update User Details
- Delete User
- Positive and Negative test cases

### Out of Scope
- Performance Testing
- Security Testing
- Automation Testing

---

## 🛠 Tools & Technologies
- Manual Testing: Excel
- API Testing: Postman
- API Type: REST
- API Base URL: https://reqres.in/api
- Documentation: Excel, Word
- OS: Windows

---

## 📂 Project Structure

User-Management-Testing/
│
├── Manual_Testing/
│ ├── Test_Plan_User_Management_System.docx
│ ├── Test_Scenarios.xlsx
│ ├── Manual_Test_Cases.xlsx
│ └── Bug_Report.xlsx
│
├── API_Testing/
│ ├── API_Test_Cases.xlsx
│ └── User_Management_Postman_Collection.json
│
├── Mapping/
│ └── UI_API_Mapping.xlsx
│
└── README.md


---

## 📄 Test Documentation
- **Test Plan** – Defines scope, approach, environment, entry/exit criteria
- **Test Scenarios** – High-level validation points
- **Manual Test Cases** – Step-by-step functional test cases
- **Bug Report** – Defect tracking with severity and priority
- **API Test Cases** – Backend validation using REST APIs
- **UI–API Mapping** – Validation between frontend actions and backend APIs

---

## 🔗 APIs Tested
| Functionality | Method | Endpoint |
|--------------|--------|----------|
| Register User | POST | /register |
| Login User | POST | /login |
| Get User | GET | /users/{id} |
| Update User | PUT | /users/{id} |
| Delete User | DELETE | /users/{id} |

---

## ✅ Conclusion
This project demonstrates complete understanding of **manual testing fundamentals**, **API testing**, and **end-to-end application validation**, making it suitable for entry-level and junior software testing roles.
