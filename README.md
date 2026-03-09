# 🔐 AutoAuth – Spring Boot Authentication System

<p align="center">
  <img src="https://img.shields.io/badge/SpringBoot-Authentication-success?style=for-the-badge&logo=springboot"/>
  <img src="https://img.shields.io/badge/Java-Backend-orange?style=for-the-badge&logo=java"/>
  <img src="https://img.shields.io/badge/MySQL-Database-blue?style=for-the-badge&logo=mysql"/>
  <img src="https://img.shields.io/badge/SpringSecurity-Secure-green?style=for-the-badge"/>
</p>

---

## 📌 Project Overview

**AutoAuth** is a secure authentication system built using **Spring Boot and Spring Security**.  
It allows users to log in using credentials stored in a **MySQL database** and redirects authenticated users to a protected home page.

The system ensures security using **BCrypt password encryption** and follows **MVC architecture**.

---

## ✨ Features

- 🔐 Secure Login Authentication using Spring Security
- 🗄 Database Authentication using MySQL
- 🔑 Password Encryption using BCrypt
- 👤 Support for Multiple Users
- 🚪 Secure Logout System
- 🎨 Attractive Login and Home UI
- 🧱 MVC Architecture
- ⚡ Fast backend with Spring Boot

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| Java | Backend Programming |
| Spring Boot | Application Framework |
| Spring Security | Authentication & Authorization |
| Spring Data JPA | ORM & Database Access |
| MySQL | Database |
| Thymeleaf | Frontend Template Engine |
| Lombok | Reduce Boilerplate Code |

---

## 📂 Project Structure

```
AutoAuth
│
├── config
│   └── SecurityConfig.java
│
├── controller
│   └── LoginController.java
│
├── entity
│   └── User.java
│
├── repository
│   └── UserRepository.java
│
├── service
│   └── CustomUserDetailsService.java
│
├── templates
│   ├── login.html
│   └── home.html
│
└── AutomatedAuthApplication.java
```

---

## ⚙️ Setup & Installation

### 1️⃣ Clone the Repository

```
git clone https://github.com/AbhayBharti96/AutoAuth.git
```

### 2️⃣ Open Project

Open the project in **IntelliJ IDEA / Eclipse**.

### 3️⃣ Configure Database

Create database in MySQL:

```
CREATE DATABASE securitydb;
```

Create users table:

```
CREATE TABLE users(
id INT PRIMARY KEY AUTO_INCREMENT,
username VARCHAR(50),
password VARCHAR(200),
role VARCHAR(50)
);
```

---

### 4️⃣ Insert User

Example user:

```
INSERT INTO users(username,password,role)
VALUES('abhay','$2a$10$MvUf4J49IzUDChEYgTQbWe4UZ/wrmuIQcBt1/Bvl5YYqJEFN4VIdO','USER');
```

---

## 🚀 Run the Application

Run the Spring Boot application:

```
AutomatedAuthApplication.java
```

Open browser:

```
http://localhost:8080/login
```

---

## 🔑 Login Credentials

Example:

```
Username: abhay
Password: 12345
```

---

## 🔄 Authentication Flow

```
Login Page
     ↓
Spring Security Filter
     ↓
CustomUserDetailsService
     ↓
UserRepository
     ↓
MySQL Database
     ↓
BCrypt Password Verification
     ↓
Authentication Success
     ↓
Redirect to Home Page
```

---

## 📸 Application Pages

### Login Page
Secure login page for authentication.

### Home Page
Protected page accessible only after successful login.

---

## 🔐 Security Features

- BCrypt Password Encryption
- Spring Security Authentication
- CSRF Protection
- Session-Based Security
- Unauthorized Access Prevention

---

## 👨‍💻 Author

**Abhay Bharti**

🎓 B.Tech Information Technology  
🏫 Lovely Professional University  

🔗 GitHub  
https://github.com/AbhayBharti96

---

## ⭐ Support

If you like this project:

⭐ Star the repository  
🍴 Fork the project  
📢 Share with others  

---
