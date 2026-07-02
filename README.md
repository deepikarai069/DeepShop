# 🛍️ DeepShop — Full Stack E-Commerce Platform

> A modern Full Stack E-Commerce application built with ☕ Java, Spring Boot, MySQL, and ⚛️ React (Vite).

Hi! 👩‍💻 I'm **Deepika Rai**, an aspiring **Java Full Stack Developer** passionate about building scalable, user-friendly web applications.

**DeepShop** is a full-stack e-commerce platform developed to gain hands-on experience with enterprise backend development using Spring Boot and modern frontend development with React. The application demonstrates a clean separation between frontend and backend through RESTful APIs while covering the core workflow of an online shopping platform.

---

# 💜 Project Overview

DeepShop is designed to simulate a real-world e-commerce application where users can browse products, manage inventory, and interact with a responsive frontend powered by a Spring Boot backend.

The project follows a layered architecture and demonstrates best practices in REST API development, database management, and frontend-backend integration.

---

# 🛠️ Tech Stack

| Layer | Technologies |
|--------|--------------|
| Backend | Java 17+, Spring Boot, Spring Data JPA, Maven |
| Database | MySQL |
| Frontend | React.js, Vite, Axios, Bootstrap |

---

# 📂 Project Structure

```text
DeepShop/
├── Ecommerce-Backend/
│   ├── controller/
│   ├── model/
│   ├── repo/
│   ├── service/
│   ├── resources/
│   │   ├── application.properties
│   │   └── data1.sql
│   └── pom.xml
│
└── Ecommerce-Frontend/
    ├── public/
    ├── src/
    │   ├── components/
    │   ├── pages/
    │   ├── App.jsx
    │   └── main.jsx
    ├── package.json
    └── vite.config.js
```

---

# 🚀 Getting Started

## 1️⃣ Backend Setup

### Create Database

```sql
CREATE DATABASE deepshop_db;
```

### Configure `application.properties`

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/deepshop_db
spring.datasource.username=root
spring.datasource.password=yourpassword

spring.jpa.hibernate.ddl-auto=update
```

### Run Backend

```bash
cd Ecommerce-Backend
mvn spring-boot:run
```

The backend will start at:

```
http://localhost:8080
```

Sample product data is automatically loaded using **data1.sql**.

---

## 2️⃣ Frontend Setup

```bash
cd Ecommerce-Frontend

npm install

npm run dev
```

Frontend runs at:

```
http://localhost:5173
```

> Update the Axios base URL if the backend is running on a different port.

---

# 📡 REST API

| Method | Endpoint | Description |
|----------|----------------|----------------|
| GET | `/products` | Fetch all products |
| GET | `/products/{id}` | Fetch product by ID |
| POST | `/products` | Add new product |
| PUT | `/products/{id}` | Update product |
| DELETE | `/products/{id}` | Delete product |

---

# ✨ Key Features

- 🛒 Browse products through REST APIs
- 📦 Product management (CRUD operations)
- ⚡ Fast React + Vite frontend
- 📱 Responsive user interface
- 🔗 RESTful communication between frontend and backend
- 🗄️ MySQL database integration using Spring Data JPA
- 🧩 Layered architecture for better maintainability

---

# 🚀 Upcoming Features

- 🔐 Spring Security + JWT Authentication
- 🛍️ Shopping Cart
- ❤️ Wishlist
- 💳 Checkout & Order Management
- 👩‍💼 Admin Dashboard
- 🔍 Product Search & Category Filters
- 📊 Order History
- ⭐ Product Reviews & Ratings

---

# 👩‍💻 About Me

### Deepika Rai

💜 Aspiring Java Full Stack Developer

I'm passionate about backend development, problem-solving, and building scalable applications using Java and Spring Boot. Currently exploring Full Stack Development while continuously improving my software engineering skills through real-world projects.

---

⭐ If you found this project helpful or interesting, feel free to give it a **Star**!
