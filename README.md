# 🧺 FreshFold Laundry Order Management System

## 🚀 Live Demo

https://freshfoldlaundryordermanagement.lovable.app

**Note:** Please sign up using any email and password to access the application.

---

## 📌 Objective

This project is a lightweight Laundry Order Management System built to help dry cleaning stores efficiently manage daily operations such as order creation, status tracking, billing, and basic analytics.

---

## 🧠 Approach

The system was built using an **AI-first approach**, leveraging tools to quickly scaffold, iterate, and validate features. Focus was placed on delivering a fully functional system within a short time frame.

---

## ✅ Features Implemented

### 1. Create Order

* Customer Name
* Phone Number
* Garments (type, quantity, price)
* Automatic bill calculation
* Unique order identification

👉 Output:

* Total bill amount generated dynamically
* Order stored in cloud database

---

### 2. Order Status Management

Each order supports the following statuses:

* RECEIVED
* PROCESSING
* READY
* DELIVERED

👉 Features:

* Status can be updated via dropdown
* Changes persist in database

---

### 3. View Orders

* List all orders
* View customer details and billing
* Real-time updates

👉 Filtering:

* By status
* By customer name / phone number

---

### 4. Basic Dashboard

Provides key business insights:

* Total number of orders
* Total revenue generated
* Orders grouped by status

---

## 💾 Data Storage

* Data is stored using Lovable Cloud database
* Persistent across sessions
* Real-time updates reflected in UI and dashboard

---

## ⚙️ Tech Stack

* Frontend + Backend: Lovable (AI app builder)
* Database: Lovable Cloud (managed storage)
* AI Tools Used: ChatGPT, Lovable

---

## 🔧 Setup Instructions

1. Open the live demo link
2. Sign up using any email and password
3. Login to the system
4. Create and manage laundry orders

---

## 🤖 AI Usage Report

### Tools Used

* Lovable (for UI, database, and app structure)
* ChatGPT (for guidance, debugging, and planning)

---

### Prompts Used

* “Build a laundry order management system with order creation, billing, and dashboard”
* “Fix authentication issue and enable signup/login”
* “Add status tracking and filtering functionality”

---

### Where AI Helped

* Rapidly generated UI and database schema
* Simplified app creation process
* Helped debug login/authentication issues
* Assisted in validating feature completeness

---

### Challenges Faced

* Initial login issues (resolved by using signup flow)
* Needed manual testing to verify all features
* Ensured correct data flow across components

---

### Improvements Made

* Verified full order lifecycle (create → update → dashboard)
* Ensured billing calculations are accurate
* Tested data persistence across sessions
* Improved usability through iterative testing

---

## ⚖️ Tradeoffs

* Did not implement a custom backend (used managed backend)
* Focused on functionality over advanced UI design
* Limited input validation due to time constraints

---

## 🔮 Future Improvements

* Build custom backend using Node.js / Express
* Add authentication roles (admin/user)
* Add estimated delivery date feature
* Enable search by garment type
* Improve UI/UX design
* Deploy with custom domain

---

## 📊 Evaluation Criteria Coverage

| Requirement          | Status         |
| -------------------- | -------------- |
| Order Creation       | ✅ Completed    |
| Status Management    | ✅ Completed    |
| View & Filter Orders | ✅ Completed    |
| Dashboard            | ✅ Completed    |
| AI Usage             | ✅ Demonstrated |
| Data Storage         | ✅ Implemented  |
| Deployment           | ✅ Live         |

---

## 🏁 Conclusion

This project demonstrates the effective use of AI tools to quickly design, build, and validate a working system. The focus was on delivering a functional, clean, and practical solution within the given time constraints.
