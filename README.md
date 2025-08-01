# 🏦 Banking Management System – Java + JDBC

A simple console-based Banking System built using Java and JDBC with MySQL.

## 🚀 Features

- User Registration and Login
- Open Bank Accounts
- Credit and Debit Money
- Transfer Funds Between Accounts
- Check Balance
- Secure PIN Verification
- MySQL Integration via JDBC

## 🧰 Technologies

- Java (JDK 21)
- JDBC
- MySQL
- Git

## 🛠️ Setup Instructions

1. Install Java and MySQL
2. Create a database `bank_db`
3. Update DB credentials in `BankingApp.java`:
   ```java
   private static final String url = "jdbc:mysql://localhost:3306/bank_db";
   private static final String username = "your-username";
   private static final String password = "your-password";
