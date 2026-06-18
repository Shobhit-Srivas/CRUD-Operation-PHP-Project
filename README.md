# 🚀 CRUD Operation PHP Project

<div align="center">

# 📋 PHP CRUD Application with Image Upload

### Built using PHP, MySQL & Bootstrap

<img src="https://img.shields.io/badge/PHP-8+-777BB4?style=for-the-badge&logo=php" />
<img src="https://img.shields.io/badge/MySQL-Database-orange?style=for-the-badge&logo=mysql" />
<img src="https://img.shields.io/badge/Bootstrap-5-purple?style=for-the-badge&logo=bootstrap" />
<img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" />

</div>

---

# 📖 Project Overview

This project is a complete **CRUD (Create, Read, Update, Delete)** web application developed using **PHP** and **MySQL**.

The application allows users to:

✅ Add new records

✅ View existing records

✅ Update records

✅ Delete records

✅ Upload user images

✅ Store data in MySQL Database

The project demonstrates fundamental concepts of backend web development and database management.

---

# 🎯 Project Objectives

The main objective of this project is to learn:

* PHP Programming
* MySQL Database Connectivity
* CRUD Operations
* Form Handling
* File Uploading
* Database Management
* Bootstrap UI Design
* Dynamic Web Development

---

# ✨ Features

## ➕ Create Record

Users can add new records using a form.

Information collected:

* User Name
* Age
* Phone Number
* Profile Image

---

## 📄 Read Records

Display all stored records in a responsive table.

The table shows:

* ID
* Name
* Age
* Phone Number
* User Image

---

## ✏️ Update Record

Users can edit previously stored information.

Editable fields:

* Name
* Age
* Phone Number
* Image

---

## 🗑️ Delete Record

Records can be removed permanently from the database.

When a record is deleted:

* Database record is removed
* Uploaded image is also deleted

---

## 🖼️ Image Upload

Users can upload profile images.

Uploaded images are:

* Stored in server directory
* Linked with user records
* Displayed inside the record table

---

# 🏗️ System Workflow

```text
User Form
    │
    ▼
PHP Processing
    │
    ▼
MySQL Database
    │
    ▼
Display Records
    │
 ┌──┴──┐
 ▼     ▼
Edit  Delete
```

---

# 🛠️ Technologies Used

| Technology     | Purpose                  |
| -------------- | ------------------------ |
| 🐘 PHP         | Backend Development      |
| 🗄️ MySQL      | Database Management      |
| 🎨 Bootstrap 5 | Frontend Design          |
| 🌐 HTML5       | Structure                |
| ⚡ CSS          | Styling                  |
| 📦 XAMPP       | Local Server Environment |

---

# 📂 Project Structure

```bash
CRUD-Operation-PHP-Project/
│
├── Create.php
├── CreateProcess.php
├── Read.php
├── update.php
├── UpdateProcess.php
├── delete.php
├── config.php
├── crud.sql
│
└── upload/
```

---

# 📄 File Explanation

## Create.php

Responsible for displaying the form to insert new records.

---

## CreateProcess.php

Processes form data and stores records into the database.

Functions:

* Receives user input
* Uploads image
* Inserts data into MySQL

---

## Read.php

Displays all records stored in the database.

Features:

* Dynamic Table
* Image Preview
* Update Button
* Delete Button

---

## update.php

Fetches existing record details and displays them in editable form.

---

## UpdateProcess.php

Updates existing records in the database.

Handles:

* Record modification
* Image replacement

---

## delete.php

Deletes selected records and removes uploaded images.

---

## config.php

Database connection file.

Used to connect PHP application with MySQL.

---

## crud.sql

Contains:

* Database Schema
* Table Structure
* Sample Records

Used to import database quickly.

---

# 🗄️ Database Structure

## Database Name

```sql
crud
```

## Table Name

```sql
record
```

### Columns

| Column | Type    |
| ------ | ------- |
| id     | INT     |
| uname  | VARCHAR |
| age    | INT     |
| number | VARCHAR |
| image  | VARCHAR |

---

# ⚙️ Installation Guide

## Step 1: Install XAMPP

Download and install XAMPP.

Start:

* Apache
* MySQL

---

## Step 2: Move Project

Copy project folder to:

```bash
xampp/htdocs/
```

Example:

```bash
xampp/htdocs/CRUD-Operation-PHP-Project
```

---

## Step 3: Create Database

Open:

```text
http://localhost/phpmyadmin
```

Create database:

```sql
crud
```

---

## Step 4: Import SQL File

Import:

```text
crud.sql
```

using phpMyAdmin.

---

## Step 5: Run Project

Open browser:

```text
http://localhost/CRUD-Operation-PHP-Project/Create.php
```

or

```text
http://localhost/CRUD-Operation-PHP-Project/Read.php
```

---

# 🎓 Learning Outcomes

After completing this project you will understand:

✅ PHP Forms

✅ CRUD Operations

✅ MySQL Integration

✅ SQL Queries

✅ Bootstrap Components

✅ File Uploading

✅ Dynamic Tables

✅ Database Connectivity

✅ Data Management

✅ Backend Development Basics

---

# 🚀 Future Enhancements

Planned improvements:

* 🔐 User Authentication
* 🔑 Login & Registration
* 📱 Responsive Dashboard
* 🔍 Search Functionality
* 📊 Pagination
* 📥 Export to Excel
* 📄 Export to PDF
* 🌙 Dark Mode
* 📧 Email Notifications
* ☁️ Cloud Deployment

---

# 👨‍💻 Author

## Shobhit Srivastava

💼 Aspiring Data Scientist

🐍 Python Developer

🌐 PHP Learner

📊 Data Analytics Enthusiast

🚀 Passionate Programmer

---

# ⭐ Support

If you found this project useful:

⭐ Star the Repository

🍴 Fork the Repository

📢 Share with Others

💬 Give Feedback

---

# 📜 License

This project is licensed under the MIT License.

---

<div align="center">

## ⭐ Star This Repository If You Like It ⭐

Made with ❤️ using PHP, MySQL & Bootstrap

</div>
