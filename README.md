# 🏢 SolaTime: Multi-Tenant SaaS Reservation Platform (Architecture Showcase)

> **Note:** This repository is an architecture showcase and case study by **Quantrix Labs**. To protect our client's intellectual property, the core source code is kept private. This document highlights the engineering challenges and architectural solutions implemented in this enterprise-grade system.

## 📌 Executive Summary
**SolaTime** is a high-performance, multi-tenant SaaS platform designed for service centers to manage time-slot reservations, user packages, and financial records. The ecosystem consists of a **Vue.js PWA** for end-users, a **Modular Flask REST API**, and an advanced **Telegram Bot** for administrative CRM and daily management.

**Tech Stack:** Python (Flask), Vue.js, PostgreSQL, SQLAlchemy, Telegram Bot API, Bash (DevOps).

---

## 🧠 Core Architectural Highlights

At **Quantrix Labs**, we build systems that scale securely and never lose data. Here is how we engineered the core modules of SolaTime:

### 1. Multi-Tenant Data Isolation
Handling multiple service centers on a single database requires strict data isolation.
* **Our Solution:** We implemented a robust "Shared Database, Shared Schema" architecture. Data isolation is enforced at the SQLAlchemy query level using Row-Level Security concepts, ensuring that no tenant can ever access another tenant's reservations or financial data.

### 2. Atomic Transactions for Data Integrity (CRM)
When an admin deletes a user, all associated data (reservations, active packages, financial history, and avatars) must be handled carefully to prevent orphaned records.
* **Our Solution:** We engineered a strict **Atomic Transaction** workflow (`db.session.rollback()`). If any part of the deletion process fails (e.g., a network glitch while deleting an avatar), the entire transaction is rolled back. This guarantees 100% database integrity with zero orphaned rows.

### 3. Advanced State Management & Race Condition Handling
Telegram bots often crash or fail to edit messages when multiple asynchronous requests hit the server (Race Conditions).
* **Our Solution:** We implemented a highly intelligent state machine for the Admin Bot. It dynamically detects whether a message should be edited or sent as a new message based on the conversation context. Furthermore, we wrapped message deletion routines in secure `try-except` blocks to gracefully handle race conditions where a message might have already been deleted by the user.

### 4. Smart Automated Disaster Recovery (DevOps)
Enterprise platforms require bulletproof backup strategies.
* **Our Solution:** We developed a custom, automated Bash script running via Cron Jobs during off-peak hours. 
  * **Dual Backup:** It creates a full `pg_dump` of the PostgreSQL database and a compressed archive of the source code (intelligently ignoring heavy folders like `node_modules` and `venv`).
  * **Smart Telegram Delivery:** The script checks the archive size. If it's under Telegram's limit (45MB), it sends the backup directly to the admin's secure chat. Otherwise, it logs the success and keeps it safely on the server.
  * **Auto-Cleanup:** It automatically purges backups older than 7 days to optimize server disk space.

### 5. Precision Querying for Financial vs. Time-Slot Data
* **Our Solution:** We optimized the SQLAlchemy ORM queries to strictly separate financial transactions (like wallet top-ups) from actual time-slot reservations using `in_()` filters. This ensures the admin dashboard renders exact daily schedules without being cluttered by financial logs.

---

## 🤝 Work With Us
Are you looking to build a scalable SaaS platform, a multi-tenant API, or an advanced automation system? 

At **Quantrix Labs**, we bridge the gap between complex business logic and clean, reliable code. 
📩 **Contact us for custom development:** [Insert Email or LinkedIn Profile Link Here]
