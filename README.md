# 🧠 BERU – Intelligent Asset Management System  

> A modern full-stack Asset Management System built for IT and Operations teams to track, assign, and manage assets seamlessly — with role-based access, audit logging, and enterprise-grade architecture.

---

## 🚀 Overview

**BERU** is a scalable web platform designed for real-world IT asset lifecycle management.  
It enables teams to manage company hardware, software, and accessories from procurement to retirement — while ensuring accountability, transparency, and compliance.

---

## Core Engineering Features

* **Stateful Asset Lifecycle Engine:** Enforces deterministic state transitions (`Procurement → Available → Assigned → Maintenance → Decommissioned`) with automated status updates on assignment, return, or disposal.
* **Transactional Audit Logging:** Records every mutation (actor, timestamp, previous state, new state) inside atomic database operations so asset records and compliance logs never desync.
* **Fine-Grained RBAC & Session Security:** Implements JWT authentication with refresh token rotation and tiered permissions across **Admins** (full system & lifecycle control), **Managers** (team allocations & approvals), and **Employees** (personal asset visibility & requests).
* **Indexed Search & Multi-Parameter Filtering:** Supports sub-second querying across asset tags, serial numbers, assignees, status, and categories using compound database indexes and paginated responses.
* **Event-Driven Email Notifications:** Automatically dispatches assignment receipts, maintenance alerts, and status updates via decoupled service hooks.
* **Operational Analytics Dashboard:** Aggregates real-time metrics on asset utilization rates, lifecycle stage distribution, and department-level allocation trends.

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
