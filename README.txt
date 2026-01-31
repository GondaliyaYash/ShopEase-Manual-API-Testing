ShopEase Manual API Testing Project

🔹 Project Overview
This project covers **manual API testing** of the ShopEase e-commerce frontend, which uses the **FakeStoreAPI** as its backend.  
The goal is to ensure all endpoints behave correctly under **both positive and negative scenarios**, and to document defects and improvement suggestions for the API.

- API Under Test:** [FakeStoreAPI](https://fakestoreapi.com)  
- Testing Type:** Manual API Testing  
- Scope:** Products, Carts, Users, Authentication APIs  
- Tools Used:** Postman  

---

🔹 Objectives
1. Validate API endpoints for expected behavior (status codes, response payload, fields).  
2. Test edge cases and negative scenarios to ensure proper error handling.  
3. Capture test execution evidence (screenshots).  
4. Document defects and create improvement suggestions.  
5. Prepare a structured Test Execution Report summarizing results.  

---

🔹 Folder Structure & Explanation
ShopEase-Manual-API-Testing/
│
├── 01_Test_Cases/
│   ├── Products_API_TestCases.xlsx      # Contains positive & negative test cases for Products endpoints
│   ├── Carts_API_TestCases.xlsx         # Contains positive & negative test cases for Carts endpoints
│   ├── Users_API_TestCases.xlsx         # Contains positive & negative test cases for Users endpoints
│   └── Auth_API_TestCases.xlsx          # Contains positive & negative test cases for Authentication endpoints
│
├── 02_Postman/
│   └── ShopEase API.postman_collection.json # Complete Postman collection for API testing
│
├── 03_Test_Execution_Evidence/
│   ├── Products/                      # Screenshots captured during Products API test execution
│   │   ├── TC_PROD_01_Response.png
│   │   └── ...
│   ├── Carts/                         # Screenshots captured during Carts API test execution
│   ├── Users/                          # Screenshots captured during Users API test execution
│   └── Auth/                           # Screenshots captured during Authentication API test execution
│
├── 04_Defect_Log/
│   └── ShopEase_API_Defect_Log.xlsx    # Defects identified during test execution with details and suggestions
│
├── 05_Test_Reports/
│   ├── Test_Execution_Report.docx      # Summary of test execution, observations, and screenshots references
│   └── API_Improvement_Suggestions.md # Recommendations to improve API behavior and design
│
└── README.md                           # Project overview and folder structure explanation


---

🔹 Key Highlights
- All endpoints tested: `/products`, `/products/{id}`, `/products/categories`, `/products/category/{categoryName}`, `/carts`, `/carts/{id}`, `/users`, `/users/{id}`, `/auth/login`.  
- Each module has **positive & negative scenarios**, including edge cases.  
- Screenshots are captured for each test case to provide **execution evidence**.  
- Defects were logged with **severity, priority, and suggestions for fixes**.  
- Test Execution Report summarizes **overall API quality**, pass/fail results, and observations.  
- Improvement Suggestions provide **actionable recommendations** for API robustness and production readiness.

---

🔹 How to Use This Project
1. Open the Postman collection (`02_Postman/ShopEase_API.postman_collection.json`)  
2. Use the environment file (`02_Postman/ShopEase_Environment.postman_environment.json`) for the base URL.  
3. Execute test cases from Excel files in `01_Test_Cases/` manually using Postman.  
4. Capture response evidence in `03_Test_Execution_Evidence/`.  
5. Update defect log in `04_Defect_Log/` for any failures.  
6. Review the **Test Execution Report** and **API Improvement Suggestions** in `05_Test_Reports/`.  

