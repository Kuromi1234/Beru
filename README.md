# 🧠 BERU – Intelligent Asset Management System  

> A modern full-stack Asset Management System built for IT and Operations teams to track, assign, and manage assets seamlessly — with role-based access, audit logging, and enterprise-grade architecture.

---

## 🚀 Overview

**BERU** is a scalable web platform designed for real-world IT asset lifecycle management.  
It enables teams to manage company hardware, software, and accessories from procurement to retirement — while ensuring accountability, transparency, and compliance.

---

## Core Features

* **JWT Authentication & Session Handling:** Secures user sessions using JWT access and refresh tokens.
* **Role-Based Access Control (RBAC):** Enforces distinct permissions and views across **Admins**, **Managers**, and **Employees**.
* **Full Asset Lifecycle Management:** Tracks assets from `Procurement` → `Assignment` → `Maintenance` → `Decommission`, automatically updating asset statuses upon assignment, return, or disposal.
* **Activity & History Logging:** Records user and asset actions with timestamps for audit readiness and traceability.
* **Dynamic Search & Filtering:** Supports real-time filtering and searching across assets and users.
* **Analytics Dashboard:** Visualizes asset utilization metrics and category trends.
* **Automated Email Notifications:** Dispatches email alerts triggered by asset assignments, status updates, and key actions.
* **Centralized Error Handling & API Layer:** Standardizes API responses, exception fallbacks, and environment-based URL configuration.
* **Responsive UI:** Built for desktop and tablet operations.[cite: 1]

---
## 🖥️ Tech Stack

### 🧱 Frontend
- React.js + Vite  
- Tailwind CSS  
- Framer Motion (for animations)  
- React Router DOM  
- Axios (API integration)  

### ⚙️ Backend
- Node.js + Express.js  
- MongoDB + Mongoose  
- JWT for authentication  
- bcrypt for password hashing  
- Nodemailer for automated emails  

### 🧩 DevOps / Deployment
- Render (Backend Hosting)  
- Netlify / Vercel (Frontend Hosting)  
- GitHub Actions (CI/CD ready)  

---


---

## 🧑‍💼 User Roles & Permissions

| Role | Permissions |
|------|--------------|
| **IT Admin** | Full CRUD access to assets, users ,Assign/unassign assets, view analytics and logs |
| **System Admin** | View all Users , assets , manage users and reset user psswwds |

---

## 🧩 Core Modules

- **Authentication Module** → Secure login + token refresh  
- **Asset Module** → Create, view, edit, and delete assets  
- **User Management Module** → Add, assign, or suspend users  
- **History Module** → Centralized audit logs  
- **Mail Module** → Action-based notifications  
- **Settings Module** → Configurable organization preferences  

---

## 🪄 Screenshots  

### 🏠 Dashboard  
![Dashboard Screenshot](./screenshots/admin-dashboard.png)

### 💼 Assets Management  
![Assets Page Screenshot](./screenshots/upload-export.png)

### 👥 Users Management  
![Users Page Screenshot](./screenshots/employee-view.png)

### 🔐 Login Page  
![Login Page Screenshot](./screenshots/login-page.png)

---

## ⚙️ Local Setup

```bash
# Clone repo
git clone https://github.com/yourusername/beru.git
cd beru

# Setup backend
cd backend
npm install
npm run dev

# Setup frontend
cd ../frontend
npm install
npm run dev
```

## 🧠 Author

**Arjun Nath**  
System Engineer | Learner
[LinkedIn]([https://www.linkedin.com/in/arjun-nath](https://www.linkedin.com/in/arjun-nath-9b436823a?lipi=urn%3Ali%3Apage%3Ad_flagship3_profile_view_base_contact_details%3BT%2Few8YzpScKXkqAM7lqkXw%3D%3D)) · [GitHub](https://github.com/Kuromi1234)
