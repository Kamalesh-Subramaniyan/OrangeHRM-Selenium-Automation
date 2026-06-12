# 🚀 OrangeHRM Selenium Automation Framework

A web automation testing project developed using **Java, Selenium WebDriver, TestNG, and Maven** to automate key functionalities of the OrangeHRM application. The framework follows the **Page Object Model (POM)** design pattern to ensure maintainability, reusability, and scalability of test scripts.

---

## 📌 Project Overview

This project demonstrates automated testing of the OrangeHRM web application by validating important business workflows such as login, employee management, leave management, dashboard navigation, and logout functionality.

The framework is designed to reduce manual testing effort and provide a structured approach for UI test automation.

---

## 🌐 Application Under Test

**OrangeHRM Demo Application**

🔗 https://opensource-demo.orangehrmlive.com

---

## 🛠️ Technology Stack

- **Language:** Java
- **Automation Tool:** Selenium WebDriver
- **Testing Framework:** TestNG
- **Build Tool:** Maven
- **Design Pattern:** Page Object Model (POM)
- **Version Control:** Git & GitHub
- **IDE:** Eclipse

---

## 📂 Project Structure

```text
Automation_project
│
├── src
│   ├── main
│   │   └── java
│   │       ├── pages
│   │       └── utils
│   │
│   └── test
│       ├── java
│       │   └── tests
│       └── resources
│
├── pom.xml
├── testng.xml
└── README.md
```

---

## ✨ Automated Features

### 🔐 Login Module
- Verify valid login functionality
- Validate authentication process
- Ensure successful user access

### 📊 Dashboard Module
- Dashboard page verification
- Navigation validation
- User session validation

### 👤 Employee Management
- Add employee workflow automation
- Employee information validation

### 📝 Leave Management
- Leave application process testing
- Leave request validation

### 🚪 Logout Functionality
- Verify successful logout
- Validate session termination

---

## 🧪 Test Components

### Page Classes
- Login
- Dashboard
- AddEmployee
- Leaveapply
- Logout

### Test Classes
- BaseTest
- LoginTest
- DashboardTest

---

## ⚙️ Prerequisites

Before running the project, ensure the following software is installed:

- Java JDK 8 or higher
- Maven
- Eclipse IDE
- Google Chrome Browser
- Git

---

## 🚀 Installation & Setup

### Clone Repository

```bash
git clone https://github.com/Kamalesh-Subramaniyan/OrangeHRM-Selenium-Automation.git
```

### Navigate to Project Folder

```bash
cd OrangeHRM-Selenium-Automation
```

### Install Dependencies

```bash
mvn clean install
```

---

## ▶️ Running the Tests

### Execute All Tests

```bash
mvn test
```

### Execute Using TestNG Suite

```bash
mvn clean test -DsuiteXmlFile=testng.xml
```

---

## 📈 Key Highlights

✅ Selenium WebDriver Automation

✅ Page Object Model (POM)

✅ Maven Project Structure

✅ TestNG Integration

✅ Reusable Test Framework

✅ Automated Validation of Core HR Workflows

✅ Scalable and Maintainable Test Design

---

## 👨‍💻 Author

**Kamalesh Subramaniyan**

B.Tech Information Technology

Interested in Software Testing, Quality Assurance, and Test Automation.

---

## 📄 License

This project is created for educational, learning, and portfolio purposes.
