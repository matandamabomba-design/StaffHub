# StaffHub — People & Leave Management System

**StaffHub** is a full-stack web application built with **Node.js, Express, MongoDB Atlas, Mongoose, and EJS** that streamlines staff directory management and employee time-off requests.

---

## Features

* **Role-Based Authentication & Portals:** Secure session-based login separating **HR Admin** and **Employee** views using middleware guards (`requireAuth` and `requireHR`).
* **Employee Self-Service Portal:**
  * View real-time remaining annual leave balance.
  * Submit new time-off requests (`Annual`, `Sick`, `Personal`, `Unpaid`) with automatic day calculation and balance validation.
  * Track request statuses (`Pending`, `Approved`, `Rejected`) and HR review notes.
* **HR Admin Portal:**
  * View organization-wide metrics (Active Employees, Pending Approvals, Approved Time Off).
  * Approve or reject leave requests with notes—automatically deducting approved paid leave days from the employee's balance.
  * Onboard new employees directly into the Staff Directory with encrypted passwords.
* **Modern Glassmorphism UI:** Responsive frosted-glass interface with a left-sidebar workspace layout and dynamic initials avatars.

---

## Tech Stack

* **Backend:** Node.js (ES Modules), Express 4
* **Database:** MongoDB Atlas & Mongoose 8
* **Templating & Styling:** EJS 3, Custom CSS3 (Glassmorphism)
* **Security & Auth:** `express-session`, `bcryptjs`, `dotenv`

---

## Project Structure

```text
StaffHub/
├── config/
│   └── db.js                 # MongoDB Atlas connection setup
├── models/
│   ├── User.js               # Staff & HR user schema
│   └── LeaveRequest.js       # Leave application schema
├── public/
│   └── css/
│       └── style.css         # Frosted-glass UI & responsive layout
├── views/
│   ├── auth/
│   │   └── login.ejs         # Split two-panel sign-in page
│   ├── partials/
│   │   ├── header.ejs        # Reusable HTML head, sidebar & flash alerts
│   │   └── footer.ejs        # Reusable closing layout
│   ├── employee-dashboard.ejs
│   └── hr-dashboard.ejs
├── .env.example              # Environment variable template
├── .gitignore
├── package.json
├── seed.js                   # Database seeder for demo accounts
└── server.js                 # Express server, middleware & routes
```

---

## Local Setup & Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/SamuelsoM3/StaffHub.git
   cd StaffHub
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure environment variables:**
   Create a `.env` file in the root directory based on `.env.example`:
   ```env
   PORT=3000
   MONGODB_URI=your_mongodb_atlas_connection_string
   SESSION_SECRET=your_random_session_secret
   HR_EMAIL=hr@staffhub.ug
   HR_PASSWORD=AdminPassword123!
   ```

4. **Seed initial demo data (optional):**
   ```bash
   npm run seed
   ```

5. **Start the server:**
   ```bash
   npm run dev
   ```
   Open **`http://localhost:3000`** in your browser.

---

## Demo Accounts (After Seeding)

| Role | Email | Password |
| :--- | :--- | :--- |
| **HR Manager** | `hr@staffhub.ug` | `AdminPassword123!` |
| **Employee** | `alice@staffhub.ug` | `Staff123!` |
