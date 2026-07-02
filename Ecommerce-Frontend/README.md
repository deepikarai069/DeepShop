# 🛍️ DeepShop — Full Stack E-Commerce Platform

> Built with ☕ Java + Spring Boot on the backend, and ⚛️ React (Vite) on the frontend.

Hi, I'm **Deepika Rai** — this is DeepShop, a full-stack online shopping application I built to strengthen my hands-on skills in Java backend development and modern React frontend workflows. It covers the core flow of an e-commerce platform: browsing products, managing a cart, and handling orders through a clean REST API.

---

## 💡 Why I Built This

I wanted a project that goes beyond simple CRUD tutorials and actually mirrors how real online stores work under the hood — a decoupled frontend and backend talking over REST, a proper database layer, and a UI that's actually usable. DeepShop is that project.

---

## 🧱 Tech Stack

| Layer      | Technologies                                  |
|------------|------------------------------------------------|
| Backend    | Java 17+, Spring Boot, Spring Data JPA, Maven  |
| Database   | MySQL                                          |
| Frontend   | React.js, Vite, Axios, Bootstrap               |

---

## 📁 Project Structure

```
DeepShop/
├── Ecommerce-Backend/       # Spring Boot REST API
│   ├── controller/          # REST endpoints
│   ├── model/                # JPA entity classes
│   ├── repo/                  # Spring Data JPA repositories
│   ├── service/               # Business logic layer
│   ├── resources/
│   │   ├── application.properties
│   │   └── data1.sql          # Seed data
│   └── pom.xml
│
└── Ecommerce-Frontend/       # React + Vite client
    ├── public/
    ├── src/
    │   ├── components/         # Reusable UI components
    │   ├── pages/               # Page-level views
    │   ├── App.jsx
    │   └── main.jsx
    ├── package.json
    └── vite.config.js
```

---

## ⚙️ Getting Started

### 1️⃣ Backend Setup

**Step 1 — Create the database**
```sql
CREATE DATABASE deepshop_db;
```

**Step 2 — Configure `application.properties`**
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/deepshop_db
spring.datasource.username=root
spring.datasource.password=yourpassword
spring.jpa.hibernate.ddl-auto=update
```

**Step 3 — Run the backend**
```bash
cd Ecommerce-Backend
mvn spring-boot:run
```

On first startup, `data1.sql` seeds the database with sample product data automatically.

The backend runs on: `http://localhost:8080`

---

### 2️⃣ Frontend Setup

```bash
cd Ecommerce-Frontend
npm install
npm run dev
```

The app will be live at: `http://localhost:5173`

> If you change the backend port, make sure to update the API base URL used in the Axios calls inside `src/`.

---

## 📡 API Reference

| Method | Endpoint          | Description           |
|--------|-------------------|------------------------|
| GET    | `/products`       | Fetch all products     |
| GET    | `/products/{id}`  | Fetch a single product |
| POST   | `/products`       | Add a new product      |
| PUT    | `/products/{id}`  | Update a product       |
| DELETE | `/products/{id}`  | Delete a product       |

---

## ✨ Current Features

- 🧾 Product listing pulled live from the Spring Boot backend
- ⚡ Fast, component-driven UI with React + Vite
- 📱 Responsive design that works across screen sizes
- 🔌 Clean separation between frontend and backend via REST

## 🚧 Planned Improvements

- [ ] Shopping cart with persistent state
- [ ] User authentication (Spring Security + JWT)
- [ ] Checkout flow with order summary
- [ ] Admin dashboard for managing inventory
- [ ] Search and category filtering

---

## 🙋 About Me

**Deepika Rai**
Java Full Stack Developer (in progress 🚀)
Feel free to connect or reach out if you'd like to discuss this project or collaborate!

---

⭐ If you found this project useful or interesting, consider giving it a star!