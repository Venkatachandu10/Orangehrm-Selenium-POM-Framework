# 🚀 OrangeHRM Selenium POM Framework

![Java](https://img.shields.io/badge/Java-17-orange?logo=openjdk)
![Selenium](https://img.shields.io/badge/Selenium-WebDriver-green?logo=selenium)
![TestNG](https://img.shields.io/badge/TestNG-Framework-red)
![Maven](https://img.shields.io/badge/Maven-Build-blue?logo=apachemaven)

A data-driven test automation framework for the **OrangeHRM** application, built with **Java, Selenium WebDriver and TestNG** using the **Page Object Model (POM)** design pattern.

## ✨ Features
- 📄 Page Object Model for clean, reusable code
- 📊 Data-driven testing with Excel files (Apache POI)
- ✅ TestNG for test execution and reports
- 🔧 Maven for build and dependency management
- 🧩 Separate packages for pages, config, driver and utilities

## 🛠️ Tech Stack
| Tool | Purpose |
|------|---------|
| Java | Programming language |
| Selenium WebDriver | Browser automation |
| TestNG | Test runner and reports |
| Maven | Build tool |
| Apache POI | Read and write Excel data |

## 📁 Project Structure
DDT_POM
    ├── datatables/          Excel test data and results
    ├── src/test/java
    │   ├── HRM/pages/       AdminLogin, AddEmployee, AdminLogout
    │   ├── config/          AppUtil
    │   ├── driverFactory/   DriverScript
    │   └── utils/           ExcelFileUtil
    ├── pom.xml
    └── testng.xml

## ▶️ How to Run
1. Clone the repo: `git clone https://github.com/Venkatachandu10/Orangehrm-Selenium-POM-Framework.git`
2. Open it in Eclipse or IntelliJ
3. Run `mvn clean test` or run `testng.xml`

## 🧪 Test Scenarios
- 🔐 Admin login and logout
- 👤 Add employee using Excel data
- 📝 Results saved to `AddEmpResults.xlsx`

## 👨‍💻 Author
**Venkata Chandu**
🔗 [GitHub](https://github.com/Venkatachandu10)

---
📌 Based on a training project.
