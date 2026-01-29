Banking Management System

A Java-based backend application that manages core banking operations such as account creation, deposits, withdrawals, balance checks, and transaction handling using JDBC and MySQL.

This project demonstrates strong fundamentals in core Java, database connectivity, and backend logic, following a clean and modular structure.

🚀 Tech Stack

Programming Language: Java
Database: MySQL
Database Connectivity: JDBC
IDE: IntelliJ IDEA
Version Control: Git & GitHub

✨ Features

Create new bank accounts
Deposit money
Withdraw money
Check account balance
Store and retrieve data using MySQL
JDBC-based database connectivity
Exception handling for invalid operations

📂 Project Structure
BankingManagementSystem/
│
├── src/
│   └── bankingmanagementsystem/
│       ├── Account.java
│       ├── AccountManager.java
│       ├── BankApp.java
│       ├── User.java
│
├── .gitignore
├── README.md



(Package and class names may vary slightly based on implementation)

🛠️ Prerequisites

Before running the project, ensure you have:
Java JDK 8 or higher
MySQL Server
IntelliJ IDEA or any Java IDE
MySQL JDBC Driver

⚙️ Database Setup

Open MySQL and create a database:

CREATE DATABASE banking_db;


Use the database:
USE banking_db;

Create required table:

CREATE TABLE accounts (
    account_id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    balance DOUBLE
);

🔗 JDBC Configuration

Update your database connection details inside the code:

String url = "jdbc:mysql://localhost:3306/banking_db";
String username = "root";
String password = "your_password";


⚠️ Do not push real passwords to GitHub
Use placeholders or environment variables if possible.

▶️ How to Run the Project

Clone the repository:
git clone https://github.com/Srinadh0604/BanlkingManagementSystem.git


Open the project in IntelliJ IDEA

Add MySQL JDBC driver to the project
Run the Main.java file

Follow the console instructions to perform banking operations

📌 Sample Operations

Create Account
Deposit Amount
Withdraw Amount
Check Balance
All operations are validated and persisted in the MySQL database.

🧪 Testing

Manual testing using console inputs
Validated edge cases like:
Insufficient balance
Invalid account ID
Negative transaction amounts



👤 Author

Srinadh Bandari

GitHub: https://github.com/Srinadh0604

📜 License

This project is licensed under the MIT License.
