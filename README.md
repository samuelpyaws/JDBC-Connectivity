# JDBC-Connectivity
JDBC-Student-Management/
│
├── src/
│   ├── DBConnection.java
│   ├── InsertData.java
│   ├── UpdateData.java
│   ├── DeleteData.java
│   └── FetchData.java
│
├── lib/
│   └── mysql-connector-j-9.x.x.jar
│
├── database/
│   └── studentdb.sql
│
├── README.md
├── .gitignore
└── LICENSE

# JDBC Student Management System

## Technologies Used
- Java
- JDBC
- MySQL
- MySQL Connector/J

## Features
✅ Database Connectivity

✅ Insert Records

✅ Update Records

✅ Delete Records

✅ Fetch Records

## Database Setup

```sql
CREATE DATABASE studentdb;

USE studentdb;

CREATE TABLE students(
    id INT PRIMARY KEY,
    name VARCHAR(50),
    course VARCHAR(50)
);
JDBC URL
jdbc:mysql://localhost:3306/studentdb
Author

Sam

### Git Commands

```bash
git init

git add .

git commit -m "Initial JDBC MySQL CRUD Project"

git branch -M main

git remote add origin https://github.com/yourusername/JDBC-Student-Management.git

git push -u origin main
Colored README Badges
# JDBC Student Management System

![Java](https://img.shields.io/badge/Java-17-orange)
![JDBC](https://img.shields.io/badge/JDBC-Connectivity-blue)
![MySQL](https://img.shields.io/badge/MySQL-Database-green)
![CRUD](https://img.shields.io/badge/CRUD-Operations-red)
![License](https://img.shields.io/badge/License-MIT-yellow)

