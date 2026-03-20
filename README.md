# 🏸 Badminton Court Booking System

## 🚀 Overview

A scalable backend system for managing badminton court reservations, supporting both **single and recurring bookings**, real-time slot management, and comprehensive facility administration for court owners.

This project is designed to reflect **real-world business scenarios**, focusing on reliability, data consistency, and maintainable architecture.

> ⚠️ Note: This repository is a **showcase version** of a team project. The original repository is private.

---

## 👨‍💻 My Role — Backend & Frontend Developer

- Designed and implemented **booking workflows** (single & recurring)
- Developed **customer booking history APIs**
- Built **RESTful CRUD APIs** for:
  - Facilities
  - Courts
  - Pricing configuration
  - Voucher management
- Implemented **validation, error handling, and security mechanisms**

---

## ⚙️ Key Features

### 📅 Booking System

- Supports **single booking** and **recurring booking**
- Prevents **double-booking** using conflict detection
- Ensures **atomic transactions** during booking & payment

### 🏢 Facility Management (Owner)

- Manage facilities, courts, and pricing
- Full **voucher lifecycle management**
- Secure APIs with role-based access

### 🔐 Production-Ready Design

- Session-based authentication
- Role-based authorization (Customer / Owner / Admin / Staff)
- Centralized error handling
- Input validation & business rule enforcement

---

## 🧠 Technical Highlights

- **RESTful API design** using Java Servlet
- Layered architecture (Controller → Service → DAO)
- Optimized SQL queries for performance
- Concurrency handling with constraints & transaction control
- Integration with external services (payment & email)

---

## 🛠 Tech Stack

- Java 17 (Jakarta Servlet API)
- Maven
- Microsoft SQL Server
- Gson (JSON processing)
- JSP, JSTL (server-side rendering)
- BCrypt (password hashing)
- VNPay (payment integration)
- Jakarta Mail (email notifications)

---

## 🔌 Example API Endpoints

### 👤 Customer Booking

```http
POST /api/single-booking/confirm-and-pay
POST /api/single-booking/apply-voucher
POST /api/recurring/confirm-and-pay
POST /api/recurring/apply-voucher
GET  /my-bookings
```

### 🏢 Owner Management

```http
GET    /api/owner/vouchers
POST   /api/owner/vouchers
DELETE /api/owner/vouchers/{id}
GET    /api/owner/vouchers/{id}/usage
```

---

## 🗄 Database

- Schema: `/database/bcbs.sql`
- Core tables:
  - Account, Facility, Court
  - Booking, BookingSlot, RecurringBooking
  - Voucher, Invoice, Payment

---

## ⚡ Real-World Considerations

- **Concurrency:** Prevents double-booking via constraints & transactions
- **Validation:** Input sanitization and business logic enforcement
- **Error Handling:** Centralized with clear API responses
- **Payment Flow:** Integrated VNPay with transactional consistency

---

## 📌 Notes

- This project was originally developed as a **team project**
- This version is used for **demonstrating my contributions**

---

## 🔗 Repository

[github.com/vsrs3/badminton-court-booking](https://github.com/vsrs3/badminton-court-booking)

---
