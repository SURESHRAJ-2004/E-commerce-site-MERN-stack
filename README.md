
# 🛍️ E-commerce Website (MERN Stack)

A full-featured **E-commerce web application** built using the **MERN Stack (MongoDB, Express.js, React.js, Node.js)**.  
It provides an end-to-end shopping experience with **user and admin interfaces**, **secure authentication**, **product management**, and **payment integration**.

---

## 🚀 Features

### 👤 User Features
- User registration and login with **JWT authentication**
- Add/remove products from **cart**
- View order history and profile

### 🛠️ Admin Features
- Manage (Add/Edit/Delete) products
- View product list and remove
- Dashboard with statistics (optional)

### 💡 Additional Features
- Fully responsive UI using **React + Css**
- RESTful API integration between frontend and backend
- MongoDB Atlas for cloud database
- Environment variable configuration for secure credentials

---

## 🧰 Tech Stack

| Layer | Technology |
|-------|-------------|
| **Frontend** | React.js, HTML, CSS, JavaScript |
| **Backend** | Node.js, Express.js |
| **Database** | MongoDB (with Mongoose ORM) |
| **Authentication** | JSON Web Tokens (JWT) & bcrypt |
| **Version Control** | Git & GitHub |

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/SURESHRAJ-2004/E-commerce-site-MERN-stack.git
cd E-commerce-site-MERN-stack


### Backend dependencies
cd backend
npm install

### Frontend dependencies
cd ../frontend
npm install
Environment Variables

### Create a .env file in the backend folder and add:

PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
PAYMENT_KEY=your_payment_key (if applicable)

---
