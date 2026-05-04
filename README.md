# ShopSphere | Multi-Role E-Commerce Platform

**ShopSphere** is a modern, full-stack e-commerce solution designed to empower independent vendors and provide customers with a seamless shopping experience. Built with a focus on security and performance, it features a responsive glassmorphic UI and AI-enhanced product discovery.

## ✨ Key Features
*   **Multi-Role Ecosystem**: Dedicated interfaces and permissions for **Customers**, **Vendors**, and **Platform Admins**.
*   **AI-Generated Visuals**: Integration with **Pollinations AI** for deterministic, context-aware product images.
*   **Secure Authentication**: Stateless JWT-based auth with passwords hashed via **bcrypt** and stored in HTTP-only cookies.
*   **Transactional Integrity**: ACID-compliant order processing ensures stock consistency during high-demand checkouts.
*   **Vendor Dashboard**: Complete product lifecycle management (CRUD) with live stock tracking.
*   **Responsive Design**: A glassmorphic UI accessible across mobile and desktop devices.

## 🛠️ Tech Stack
*   **Frontend**: AngularJS v1.8.2, Vanilla CSS3 (Custom Properties), LocalStorage persistence.
*   **Backend**: Node.js v22.x, Express.js v5.x.
*   **Database**: SQLite (Development) / MySQL 8.0 (Production-ready).
*   **Security**: JWT (JSON Web Tokens), bcryptjs, CORS protection.
*   **Services**: Pollinations AI (Image Service).

## 🏗️ System Architecture
ShopSphere follows a **Monolithic Client-Server Architecture**:
1.  **Presentation Layer**: AngularJS Single Page Application (SPA).
2.  **Application Layer**: Node.js RESTful API with custom middleware for Role-Based Access Control (RBAC).
3.  **Data Layer**: Relational SQL database maintaining integrity through foreign key constraints and atomic transactions.

## 🚀 Local Development Setup
Since this project is not currently hosted, follow these steps to run it locally:

1.  **Clone the Repository**:
    ```bash
    git clone [https://github.com/your-username/shopsphere.git](https://github.com/your-username/shopsphere.git)
    ```
2.  **Backend Setup**:
    ```bash
    cd backend
    npm install
    # Ensure your .env file contains JWT_SECRET and DB_PATH
    node server.js
    ```
3.  **Frontend Setup**:
    *   Since this is a static AngularJS SPA, you can serve the `frontend` folder using any static server (like Live Server in VS Code).
4.  **Access the App**: The default backend will run on `http://localhost:5000` (or your configured port).

## 📊 Database Schema
The system relies on core relational tables to manage the e-commerce lifecycle:
*   **USERS**: Handles multi-role credentials and authentication.
*   **VENDORS**: Tracks shop details and admin verification status.
*   **PRODUCTS**: Stores inventory linked to vendors and categories.
*   **ORDERS & ORDER_ITEMS**: Manages transactional purchasing history and stock levels.

## 👥 The Team
*   **Renee Lad** 
*   **Niyati Joshi** 
*   **Preet Badera**

---
