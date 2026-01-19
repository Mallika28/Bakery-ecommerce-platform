# E-Commerce Management Web Application

A server-rendered e-commerce web application built using **Spring Boot 3.3.2**, **Thymeleaf**, **Spring Data JPA**, and **MySQL**. This project follows a clean MVC architecture and demonstrates core e-commerce management features such as product and category administration through an intuitive web interface.

---

## Tech Stack

**Backend**
- Java 17  
- Spring Boot 3.3.2  
- Spring MVC  
- Spring Data JPA + Hibernate  
- Thymeleaf (server-side UI)

**Database**
- MySQL (mysql-connector-j)

**Build & Tools**
- Maven  
- Spring Boot Test  
- Git & GitHub

---

## Features

- Admin module for managing application data  
- Product management (Add, Edit, View, Delete)  
- Category management (Add, Edit, View, Delete)  
- Server-rendered UI using Thymeleaf templates  
- Layered architecture with Controller → Service → Repository  
- Database persistence using JPA and Hibernate  

---

## Project Architecture

The application follows a structured MVC design pattern:

- Controller Layer -> Handles user requests and page routing
- Service Layer -> Contains business logic
- Repository Layer -> Database interaction using JPA
- Entity Layer -> Data models mapped to MySQL tables
- Templates -> Thymeleaf-based UI pages

---

## Project Structure

```src/main/java/com/project
├── EcommerceprojectApplication.java
├── controller
│ ├── AdminController.java
│ └── PageController.java
├── dto
│ └── ProductDto.java
├── entity
│ ├── Admin.java
│ ├── Category.java
│ └── Product.java
├── repository
│ ├── AdminRepository.java
│ ├── CategoryRepository.java
│ └── ProductRepository.java
└── service
├── AdminService.java
├── CategoryService.java
└── ProductService.java

src/main/resources
├── static
│ ├── images/
│ └── productImages/
├── templates
│ ├── index.html
│ ├── shop.html
│ ├── products.html
│ ├── viewProduct.html
│ ├── categories.html
│ ├── categoriesAdd.html
│ ├── productsAdd.html
│ ├── admin.html
│ ├── login.html
│ ├── register.html
│ └── userform.html
└── application.properties
