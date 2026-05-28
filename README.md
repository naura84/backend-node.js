# 📡 REST API — Library & Academic Management

> Production-grade Node.js REST API with advanced MongoDB aggregations,
> covering 3 business domains: library, academic and commercial.

![Node.js](https://img.shields.io/badge/Node.js-16+-339933?logo=node.js)
![Express](https://img.shields.io/badge/Express-4.x-000000?logo=express)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb)
![Mongoose](https://img.shields.io/badge/Mongoose-ODM-880000)

## ✨ Key Features

- 🏗️ Clean MVC architecture (Models / Controllers / Routes / Middlewares)
- 🔍 Advanced search with pagination and filters
- 📊 Complex MongoDB aggregations ($lookup, $group, $sort)
- 💰 Dynamic price calculation server-side
- 📈 Per-user spending statistics & top authors analytics
- 🛡️ Centralized error handling (404, 500)

---

## 1. Overview

This project is a REST API built with **Node.js**, **Express** and **MongoDB**. It supports three business domains:

1. Library management: authors, books, publishers, categories, and articles.
2. Academic management: students, classes, and student-class relationships.
3. Commercial management: orders, user spending, and statistical reporting.

The API emphasizes advanced NoSQL relationships, data validation, and powerful aggregation pipelines.

---

## 2. Project Structure

The application follows an MVC pattern for clear responsibility separation:

- `models/` — Mongoose schemas for Book, Author, Order, Student, Class, User, Article, etc.
- `controllers/` — Business logic, aggregation queries, and calculation handlers.
- `routes/` — API endpoints mapped to controller methods.
- `middlewares/` — Error handling and request-level middleware.
- `index.js` — Main entry point that boots the server and connects to MongoDB.

---

## 3. Data Model

Data relationships mostly rely on Mongoose references (`ObjectId`) to keep the model normalized and consistent.

- `Book` — title, ISBN, price, authors, publisher, categories.
- `Student` — name, age, class reference.
- `Order` — user reference, book items, calculated amount, status.
- `Class` — name, level, teacher.
- `User` — name, email, order spending stats.
- `Article` — title, content, published date, author reference.

---

## 4. API Examples

### 4.1 Academic Management

- `POST /api/students` — Create a new student.

```json
{ "name": "John Doe", "age": 22, "class_id": "CLASS_ID" }
```

- `GET /api/students/details` — Retrieve students with full class details using `$lookup`.

### 4.2 Library Search

- `GET /api/books?search=miserables` — Search books by title or summary with pagination.
- `GET /api/books/stats/top-authors` — Return the top 5 authors by book count.

### 4.3 Orders & Statistics

- `POST /api/orders` — Create an order with server-side price lookup.

```json
{
  "userId": "USER_ID",
  "items": [{ "bookId": "BOOK_ID", "quantity": 2 }]
}
```

- `GET /api/orders/stats` — Aggregate total spending and order counts per user.

---

## 5. Main Routes

### 5.1 Students

- `POST /api/students` — Create a student and validate the class.
- `GET /api/students` — List all students.
- `GET /api/students/details` — Aggregate student records with class info.

### 5.2 Books and Authors

- `POST /api/authors` — Create a new author.
- `GET /api/books` — Search books with filters and pagination.
- `GET /api/books/stats/top-authors` — Aggregate top authors by published books.

### 5.3 Orders

- `POST /api/orders` — Create an order and calculate total amount from book prices.
- `GET /api/orders` — List orders with optional `userId` filtering.
- `GET /api/orders/stats` — Aggregate spending totals per user.

### 5.4 Articles

- `POST /api/articles` — Publish an article with title, body, date, and author.
- `GET /api/articles` — Retrieve all articles sorted by date.
- `GET /api/articles` — Aggregate articles with author details and publication counts.

---

## 6. Installation

### Prerequisites

- Node.js v16 or higher
- MongoDB local instance or MongoDB Atlas cluster

### Setup

1. Clone the repository:

```bash
git clone https://github.com/naura84/backend-node.git
cd backend-node
```

2. Install dependencies:

```bash
npm install
```

3. Create a `.env` file at the project root:

```env
PORT=3000
MONGO_URI=mongodb+srv://<user>:<password>@cluster.mongodb.net/your_database
```

4. Start the application:

```bash
npm start
# or for development
npm run dev
```

The API will be available at `http://localhost:3000`.
