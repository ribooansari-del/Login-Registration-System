# 🔐 Login & Registration System

A simple and secure authentication system built with **PHP**, **MySQL**, **HTML**, and **CSS**.


## ✨ Features

- User registration with validation
- Secure login (username or email)
- Password hashing with `password_hash()`
- Session-based authentication
- Protected dashboard page
- Responsive CSS design
- PDO prepared statements (SQL injection protection)

## 📁 Project Structure
 
- config.php : Database connection
- index.php : Login page
- register.php : Registration page
- dashboard.php : Protected page
- logout.php : Logout script
- style.css : Styling


## 🔒 Security

- Passwords hashed using password_hash()
- PDO prepared statements against SQL injection
- Session-based authentication
- Input validation and sanitization

## 📝 Usage

- Register a new account
- Login with username/email and password
- Access protected dashboard
- Logout to end session