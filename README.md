
# Simple Blog Application (Java Maven Web App)

A clean, good-looking blog web application built with **Spring Boot**, **Thymeleaf**, **Bootstrap**, and **H2**. Supports creating, viewing, editing, and deleting posts.

## ✨ Features
- Create blog posts (title, content, author)
- View list of posts and individual post pages
- Edit and Delete posts
- Responsive UI with Bootstrap

## 🗂 Project Structure
```
simple-blog-app/
  src/main/java/...         # Java source
  src/test/java/...         # JUnit tests
  pom.xml
  README.md
```

## 🚀 Run Locally
```bash
cd simple-blog-app
mvn clean package
mvn spring-boot:run
# open http://localhost:8080
```

## 🧪 Tests
```bash
mvn test
```

## 🛠 Tech Stack
- Spring Boot 3 (Web, Thymeleaf, JPA, Validation)
- H2 (in-memory database)
- Bootstrap 5
