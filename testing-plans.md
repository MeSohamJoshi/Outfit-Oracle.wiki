# Outfit Oracle – Test Plan

## Project Overview

**Outfit Oracle** is a smart wardrobe management web application that allows users to manage clothing items, register/login securely via Firebase, and organize outfit preferences.

- **Frontend:** React.js
- **Backend:** Node.js, Express, MongoDB
- **Authentication:** Firebase
- **Testing Framework:** Jest (for backend)

---

## Purpose of Testing

The purpose of testing is to:

- Ensure that each backend function works correctly
- Catch bugs early and prevent them from reaching users
- Validate how the app handles edge cases and errors
- Ensure data consistency and input validation
- Confirm integrations (Firebase, MongoDB) function correctly

---

## Tester Role

- Created and worked on a **separate Git branch** named `Testing`
- Set up **Jest** for backend testing
- Wrote test files for user and wardrobe modules
- Used **mocking** to simulate Firebase Auth and MongoDB
- Performed basic manual UI testing on login, signup, and wardrobe components

---

## Modules for test

### 1. **User Management**
- **File:** `Backend/data/users.js`
- **Function:** `createUser(firstName, lastName, email, password)`
- **Tests include:**
  - Valid user registration
  - Duplicate email handling
  - Invalid email or password formats
  - Missing required fields

### 2. **Wardrobe Items**
- **File:** `Backend/data/wardrobe.js`
- **Function:** `createWardrobeItem(userId, category, name, image)`
- **Tests include:**
  - Valid wardrobe item creation
  - Invalid category
  - Invalid or missing userId
  - Empty or invalid item name

### 3. **Data Validation**
- **File:** `Backend/helpers.js`
- **Functions:** `validateEmail`, `validateId`, `checkIsProperString`, etc.
- **Note:** Helpers tested indirectly through other modules and directly in `helpers.test.js`

---
## Types of Testing 

- **Unit Testing**: Testing individual backend functions in isolation.
- **Integration Testing**: Testing modules with mocked dependencies (e.g., Firebase, MongoDB).
- **Negative Testing**: Passing invalid or missing data to verify error handling.
- **Mock Testing**: Using Jest to simulate Firebase and MongoDB services.
- **Manual UI Testing**: Checking the login, signup, and wardrobe flows manually in the browser.

---

## Test Files 

| File Name          | Description                              |
|--------------------|------------------------------------------|
| `users.test.js`    | Tests user creation and error handling   |
| `wardrobe.test.js` | Tests wardrobe item creation scenarios   |

---

## Tools and Technologies Used

- **Jest:** JavaScript testing framework
- **Mock Functions:** For Firebase and MongoDB
- **Git (Branching):** Used `Testing` branch for all test work
- **VS Code:** Code editor for writing and managing test scripts

---

## Importance of Testing

- Prevents bugs from reaching users
- Ensures backend logic works under all conditions
- Helps maintain app quality as features grow
- Builds trust in the product and development process

---

