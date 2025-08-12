# 📝 To-Do List Application (Java + Spring Boot)

A simple **To-Do List backend application** built using **Java** and **Spring Boot**.  
It provides REST APIs to create, update, delete, and fetch tasks.  
Perfect for learning CRUD operations with Spring Boot and integrating with a frontend or mobile app.

---

## 🚀 Features
- ➕ Add new tasks
- 📋 View all tasks
- ✏️ Update task details
- ✅ Mark tasks as completed
- ❌ Delete tasks
- ⚡ REST API with JSON responses

---

## 🛠️ Tech Stack
- **Java 17**
- **Spring Boot 3.x**
- **Spring Data JPA**
- **MySQL** (or **H2 Database** for testing)
- **Maven** (build tool)

---

## 📦 Prerequisites
Make sure you have the following installed:
- **Java 17** or later → [Download](https://adoptium.net/)
- **Maven 3.8+** → [Download](https://maven.apache.org/download.cgi)
- **MySQL** (or use H2 in-memory DB)
- **IDE**: IntelliJ IDEA / VS Code / Eclipse

---

## ⚙️ Installation & Run

1️⃣ **Clone the repository**
```bash
git clone https://github.com/YOUR-USERNAME/todo-list-springboot.git
cd todo-list-springboot

spring.datasource.url=jdbc:mysql://localhost:3306/todolist
spring.datasource.username=root
spring.datasource.password=yourpassword
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

mvn spring-boot:run


