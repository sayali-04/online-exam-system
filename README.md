# 🚀 Online Examination System – Java Spring Boot

\<p align="center">   \<img src="[https://img.shields.io/badge/Java-17-blue?style=for-the-badge&logo=java&logoColor=white](https://img.shields.io/badge/Java-17-blue?style=for-the-badge\&logo=java\&logoColor=white)" alt="Java 17">   \<img src="[https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen?style=for-the-badge&logo=springboot&logoColor=white](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen?style=for-the-badge\&logo=springboot\&logoColor=white)" alt="Spring Boot">   \<img src="[https://img.shields.io/badge/Spring%20Security-6.x-green?style=for-the-badge&logo=springsecurity&logoColor=white](https://img.shields.io/badge/Spring%20Security-6.x-green?style=for-the-badge\&logo=springsecurity\&logoColor=white)" alt="Spring Security">   \<img src="[https://img.shields.io/badge/MySQL-Database-blue?style=for-the-badge&logo=mysql&logoColor=white](https://img.shields.io/badge/MySQL-Database-blue?style=for-the-badge\&logo=mysql\&logoColor=white)" alt="MySQL">   \<img src="[https://img.shields.io/badge/Maven-Build%20Tool-red?style=for-the-badge&logo=apachemaven&logoColor=white](https://img.shields.io/badge/Maven-Build%20Tool-red?style=for-the-badge\&logo=apachemaven\&logoColor=white)" alt="Maven"> \</p>

## 📌 Project Overview

The **Online Examination System** is a web-based application developed using **Java, Spring Boot, Spring Security, Thymeleaf, and MySQL**.

It provides a platform for administrators to manage examinations and questions, while students can register, log in, and participate in timed multiple-choice examinations.

The system automates exam evaluation, calculates student scores, and provides performance reports.

## ✨ Key Features

### 👨‍💻 Admin Features

- Secure administrator login.
- Admin dashboard.
- Create, update, view, and delete examinations.
- Manage MCQ questions.
- Manage examination question banks.
- View student examination submissions.

### 🎓 Student Features

- Student registration and login.
- Student dashboard.
- View available examinations.
- Attend timed multiple-choice examinations.
- Automatic submission when the examination timer expires.
- Automatic answer evaluation and score calculation.
- View examination results and performance reports.

## 🛠️ Tech Stack

| Category             | Technologies                    |
| -------------------- | ------------------------------- |
| Programming Language | Java 17                         |
| Backend Framework    | Spring Boot 3                   |
| Security             | Spring Security                 |
| Frontend             | Thymeleaf, HTML, CSS, Bootstrap |
| Database             | MySQL                           |
| ORM                  | Spring Data JPA, Hibernate      |
| Build Tool           | Maven                           |
| IDE                  | IntelliJ IDEA                   |

## 🏗️ Application Architecture

The application follows a layered architecture to maintain separation of responsibilities.

- **Controller Layer:** Handles incoming web requests and application navigation.
- **Service Layer:** Contains business logic and examination-related operations.
- **Repository Layer:** Handles database operations using Spring Data JPA.
- **Database Layer:** Stores user, examination, question, and result information.

## 📸 Screenshots

### Admin Dashboard



### Manage Examinations



### Manage Questions



### Student Examination Page



## ⚙️ Installation and Setup

### Prerequisites

Make sure you have installed:

- Java 17 or later
- MySQL Server
- Maven
- IntelliJ IDEA, Eclipse, or another Java IDE
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Sayali-04/online-exam-system.git
cd online-exam-system
```

### 2. Create the MySQL Database

Open MySQL Workbench or MySQL Command Line and execute:

```sql
CREATE DATABASE examdb;
```

### 3. Configure Database Connection

Open:

`src/main/resources/application.properties`

Configure your MySQL credentials:

```properties
spring.application.name=online-exam
server.port=8080

spring.datasource.url=jdbc:mysql://localhost:3306/examdb
spring.datasource.username=root
spring.datasource.password=YOUR_MYSQL_PASSWORD

spring.jpa.database-platform=org.hibernate.dialect.MySQLDialect
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

file.upload-dir=./uploads/
```

Replace `YOUR_MYSQL_PASSWORD` with your local MySQL password.

**Important:** Do not commit your actual database password to GitHub.

### 4. Run the Application

Using the Maven wrapper on Windows:

```bash
mvnw.cmd spring-boot:run
```

Alternatively, run `OnlineExamApplication.java` from your IDE.

### 5. Access the Application

Once the application starts, open:

```text
http://localhost:8080
```

## 🎯 Learning Outcomes

Through this project, I gained practical experience in:

- Developing web applications using Java and Spring Boot.
- Implementing authentication and role-based access using Spring Security.
- Integrating MySQL with Spring Data JPA and Hibernate.
- Building web interfaces using Thymeleaf.
- Implementing examination workflows and timer-based submission.
- Applying layered architecture and backend development concepts.

## 🔮 Future Improvements

- Add email notifications for examination results.
- Implement advanced examination analytics.
- Add more question types.
- Improve examination scheduling and management.

## 👩‍💻 Author

**Sayali Pawar**

- GitHub: [Sayali-04](https://github.com/Sayali-04)
- LinkedIn: [Sayali Pawar](https://www.linkedin.com/in/sayali-pawar-3015532b5/)

---

⭐ If you find this project useful, feel free to explore the repository!
