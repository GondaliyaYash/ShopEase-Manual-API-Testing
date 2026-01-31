# API Improvement Suggestions

## **Introduction**

* Suggestions are derived from executed test cases and observed defects in Products, Carts, Users, and Auth modules.

## **Category-wise Suggestions**

#### **1\. Error Handling**

* Return **404 Not Found** for non-existing product, cart, and user IDs instead of 200 OK.

* Standardize error response messages and status codes across all endpoints.

#### **2\. Input Validation**

* Enforce **mandatory field validation** on POST/PUT requests (Products, Users, Carts).

* Reject incomplete payloads with **400 Bad Request**.

#### **3\. Response Consistency**

* POST `/users` should return **full user object** (id, name, username, email).

* PUT responses should consistently return updated objects with all requested changes.

#### **4\. API Design Improvements**

* Ensure **dependent APIs** (like `/products/{id}` after `/products`) behave predictably.

* Provide **clear messages** for invalid IDs or malformed requests.

* Maintain a consistent **JSON schema** across all endpoints.

## 

## **Defects Reference (Optional Mapping)**

* DEF\_PROD\_01 → GET `/products/{id}` with invalid ID → Return 404

* DEF\_PROD\_05 → POST `/products` missing fields → Enforce 400 Bad Request

* DEF\_USER\_04 → POST `/users` missing fields → Enforce strict validation

* DEF\_CART\_02 → PUT `/carts/{id}` invalid cart → Return 404

## **Overall Recommendation**

* Backend team should implement **strict validation, proper error handling, and consistent responses** to make the API production-ready.

