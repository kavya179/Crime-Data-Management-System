# 🚨 Crime Management System 🚨

A robust, console-based **Crime Management System** built in Java that utilizes JDBC (Java Database Connectivity) to interface with a MySQL relational database. The platform features strict role-based access control, allowing Citizens, Investigating Officers, and System Administrators to seamlessly report, track, assign, and resolve criminal incident logs.

---

## 📌 Key System Modules

### 👤 1. Citizen / User Portal
- **Secure Onboarding:** Full validation for account registration (`Sign-Up`) and `Log-In` authentication, ensuring correct email formats and standard 6-digit access pins.
- **Incident Reporting:** File an incident under specific categories (Theft, Assault, Fraud, Vandalism, or custom parameters) with detail logs and precise location tagging.
- **Case Track & Export:** Review real-time status updates on submitted reports, perform safe deletions with custom transactional database confirmations (`commit`/`rollback`), and export official digital statement copies as native `.txt` files via Java File I/O.

### 🛡️ 2. Admin Control Dashboard
- **Dynamic Schema Deployment:** Automatically initializes the core relational database structure (`Admin`, `Officer`, and `Crime_Officer_Assign` tables) securely upon launch.
- **Officer Allocation:** Manage law enforcement rosters and delegate active case files directly to specific investigation IDs.
- **Real-Time Analytics:** Access aggregated database statistics mapping total registered accounts, unresolved reports, and a location matrix highlighting peak high-traffic zones.

### 👮 3. Officer Investigative Panel
- **Targeted Worklist:** Access a personalized investigation queue containing only cases explicitly delegated to that individual's unique Officer ID.
- **Status Progression:** Move assigned files through custom lifecycle updates (e.g., updating case status to *In Progress* or *Resolved*) upon completing field findings.

---

## 🛠️ Tech Stack & Design Principles

- **Language:** Java (Object-Oriented Architecture, Class Inheritance, Explicit Exception Handling)
- **Database:** MySQL
- **API Connectivity:** Java Database Connectivity (JDBC) API using `PreparedStatement` models to defend against SQL Injection vulnerabilities.
- **In-Memory Caching:** High-performance data structures including `ArrayList`, `HashMap`, and `LinkedHashMap` for fast key-value lookups, user email cross-referencing, and ordered analytical rendering.

---

