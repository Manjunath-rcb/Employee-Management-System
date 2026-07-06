# Employee Management System

A full-stack **Employee Management System** developed using **Spring Boot**, **Java**, **Spring Data JPA**, **MySQL**, and **Maven**. This application provides complete **CRUD (Create, Read, Update, Delete)** functionality for managing employee records through REST APIs and a user-friendly web interface.

---

# 📌 Project Overview

The Employee Management System is designed to simplify employee data management within an organization. It enables users to add, view, update, and delete employee information efficiently.

This project was developed to gain hands-on experience in:

- Spring Boot
- REST API Development
- Spring Data JPA
- MySQL Database
- Maven
- CRUD Operations
- Git & GitHub

---

# 🚀 Features

- Add New Employee
- View All Employees
- Search Employee by ID
- Update Employee Details
- Delete Employee
- RESTful APIs
- Responsive User Interface
- Database Integration using MySQL
- Layered Architecture
- Maven Build Automation

---

# 🛠️ Tech Stack

## Backend

- Java 17
- Spring Boot
- Spring Data JPA
- Spring Web
- Maven

## Database

- MySQL

## Frontend

- HTML
- CSS
- Bootstrap
- JavaScript

## Tools

- Git
- GitHub
- VS Code / IntelliJ IDEA / Eclipse

---

# 📂 Project Structure

```text
Employee-Management-System
│
├── src
│   ├── main
│   │   ├── java
│   │   │   ├── controller
│   │   │   ├── service
│   │   │   ├── repository
│   │   │   ├── entity
│   │   │   └── EmployeeManagementApplication.java
│   │   │
│   │   ├── resources
│   │   │   ├── application.properties
│   │   │   ├── static
│   │   │   └── templates
│
├── pom.xml
├── README.md
└── target
```

---

# ⚙️ Prerequisites

Install the following before running the application:

- Java 17
- Maven
- MySQL
- Git

---

# 📥 Clone Repository

```bash
git clone https://github.com/Manjunath-rcb/Employee-Management-System.git

cd Employee-Management-System
```

---

# 🗄️ Configure Database

Update your `application.properties` file with your MySQL credentials.

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/employeedb
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

---

# 🔨 Build the Project

```bash
mvn clean install
```

or

```bash
mvn clean package
```

---

# ▶️ Run the Application

Using Maven

```bash
mvn spring-boot:run
```

or

Run the generated JAR file

```bash
java -jar target/*.jar
```

---

# 🌐 Application URL

```
http://localhost:8080
```

---

# 📡 REST API Endpoints

| Method | Endpoint | Description |
|----------|----------------------|---------------------------|
| GET | /employees | Get All Employees |
| GET | /employees/{id} | Get Employee by ID |
| POST | /employees | Add New Employee |
| PUT | /employees/{id} | Update Employee |
| DELETE | /employees/{id} | Delete Employee |

---

# 🗃️ Database Schema

Example Employee Table

| Column | Type |
|---------|------|
| id | Long |
| firstName | String |
| lastName | String |
| email | String |

---

# 🔄 Application Workflow

```
User
   │
   ▼
Web Browser
   │
   ▼
Spring Boot Controller
   │
   ▼
Service Layer
   │
   ▼
Repository (JPA)
   │
   ▼
MySQL Database
```

---

# 📚 Learning Outcomes

This project helped me understand:

- Spring Boot Fundamentals
- REST API Development
- CRUD Operations
- Spring Data JPA
- MySQL Database Integration
- Layered Architecture
- Maven Build Lifecycle
- Git Version Control
- GitHub Repository Management

---

# 🚀 Future Enhancements

- Spring Security Authentication
- JWT Authorization
- Employee Login System
- Department Management
- Role-Based Access Control
- Swagger API Documentation
- Docker Containerization
- Jenkins CI/CD Pipeline
- Kubernetes Deployment
- AWS Cloud Deployment

---

# 👨‍💻 Author

**Manjunath Gowda**

Cloud & DevOps Engineer

### GitHub

https://github.com/Manjunath-rcb

### LinkedIn

https://www.linkedin.com/in/manjunath-gowda/

---

# 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push your branch
5. Open a Pull Request

---

# ⭐ Support

If you found this project helpful, please give it a **Star ⭐** on GitHub.

---

# 📄 License

This project is created for educational and learning purposes.

Feel free to fork, modify, and improve it.

---

## 🙏 Thank You

Thank you for visiting this repository.

Happy Coding! 🚀
