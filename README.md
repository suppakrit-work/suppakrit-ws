# 🍸 Nightbar Database Management System

**This project is developed as part of the Database Programming Laboratory (CSS326) course.**

---

## 📌 Project Overview

Nightbar Database Management System เป็นระบบฐานข้อมูลและเว็บแอปพลิเคชันสำหรับบริหารจัดการร้าน Night Bar ครอบคลุมการทำงานตั้งแต่หน้าร้านจนถึงระบบหลังบ้าน

ระบบนี้ถูกพัฒนาในรายวิชา **Database Programming Laboratory (CSS326)** เพื่อฝึกทักษะด้าน Database Design, SQL Programming และ Web-based Database Systems

รองรับการทำงานหลัก ๆ เช่น:

* การจัดการลูกค้า (Customers)
* การจัดการสินค้า/เครื่องดื่ม (Drinks & Products)
* การจัดการคำสั่งซื้อ (Orders)
* การชำระเงิน (Payments)
* การจองโต๊ะ (Table Booking)
* การจัดการพนักงาน (Staff Management)
* ระบบผู้ดูแลระบบ (Admin/Superadmin)
* ระบบอัตโนมัติ (Cron Jobs)

---

## 🧩 System Roles

### 👤 Customer

* ดูเมนูเครื่องดื่ม
* จองโต๊ะ
* สั่งซื้อ
* ยกเลิกการจอง

### 👨‍🍸 Staff

* จัดการสถานะโต๊ะ
* ตรวจสอบออเดอร์
* อัปเดตการให้บริการ

### 👨‍💼 Admin / Superadmin

* จัดการข้อมูลพนักงาน
* จัดการข้อมูลสินค้า
* จัดการร้าน/สาขา
* ตรวจสอบ log ระบบ
* ควบคุมสิทธิ์การเข้าถึงฐานข้อมูล

---

## 🗄 Database System
The database schema is designed using relational modeling principles and normalized to reduce redundancy and improve data integrity.

ไฟล์ฐานข้อมูลหลัก:

```
project.sql
```

ประกอบด้วย:

* Tables
* Relations
* Foreign Keys
* Constraints
* Sample Data
* Access Control

---

## ⚙️ Technologies Used

**Backend:** PHP  
**Database:** MySQL  
**Frontend:** HTML, CSS  
**Automation:** Cron Jobs  
**Server:** XAMPP / Apache  
**Version Control:** Git & GitHub

---

## 📁 Project Structure

```text
Nightbar-DBMS/
├─ project.sql
├─ Database access control SQL.txt
├─ Cron reminder.txt
└─ project/
   ├─ connect.php
   ├─ cron_connect.php
   ├─ cron/
   │  ├─ release_expired_holds.php
   │  ├─ reset_tables_hourly.php
   │  ├─ send_deadline_warnings.php
   │  └─ logs...
   ├─ customer/
   ├─ staff/
   └─ superadmin/
```

---

Functions:

* Auto release expired table holds
* Reset table status
* Send deadline notifications
* System logging

---

## 🔐 Security System

* Role-based access control
* Database privileges separation
* Admin permission system
* Secure database connection
* Log auditing

---

## 📊 Features Summary

* Table booking system
* Order management
* Payment system
* Staff management
* Admin control panel
* Cron automation
* Database access control
* Logging system
* Multi-role architecture
