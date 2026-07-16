# 🍽️ Restaurant Management System

A full-stack Restaurant Management System designed to streamline restaurant operations, including customer ordering, menu management, inventory tracking, delivery management, and administrative tasks. The system provides separate interfaces for customers, drivers, and administrators to ensure efficient restaurant workflow management.

---

## 📌 Features

### 👨‍🍳 Admin Panel

* Manage food items and menus
* Inventory management
* Customer management
* Order management
* Restaurant staff management
* Dashboard for monitoring operations
* FAQ management
* Chat functionality

### 👥 Customer Portal

* Browse restaurant menu
* Add items to cart
* Place food orders
* View order history
* Real-time customer support chat
* FAQ section
* Responsive user interface

### 🚚 Driver Portal

* View assigned deliveries
* Track delivery locations using Google Maps
* Manage delivery status
* View delivery history
* Driver authentication and account management

---

## 🛠️ Technologies Used

### Frontend

* React.js
* React Router
* CSS3
* Axios
* React Icons
* Google Maps API

### Backend

* Node.js
* Express.js
* MongoDB
* Mongoose

### Additional Tools

* EmailJS
* React Toastify
* JWT Authentication
* REST APIs

---

## 📂 Project Structure

```bash
Restaurant-Management-System/
│
├── Admin/
│   ├── frontend/
│   └── backend/
│
├── Customer/
│   ├── frontend/
│   └── backend/
│
├── driver/
│   ├── src/
│   └── public/
│
└── frontendCus/
```

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Restaurant-Management-System.git
cd Restaurant-Management-System
```

### 2. Install Dependencies

#### Admin Backend

```bash
cd Admin/backend
npm install
```

#### Customer Frontend

```bash
cd frontendCus
npm install
```

#### Driver Portal

```bash
cd driver
npm install
```

---

## ▶️ Running the Application

### Start Backend Server

```bash
cd Admin/backend
npm start
```

### Start Customer Frontend

```bash
cd frontendCus
npm start
```

### Start Driver Frontend

```bash
cd driver
npm start
```

---

## 🔑 Environment Variables

Create a `.env` file and configure the required environment variables:

```env
MONGO_URI=your_mongodb_connection_string
PORT=5000
JWT_SECRET=your_secret_key
GOOGLE_MAPS_API_KEY=your_api_key
```

---

## 📱 Modules

### Customer Module

* Home Page
* Menu Page
* Shopping Cart
* FAQ Management
* Live Chat Support

### Admin Module

* Food Management
* Menu Management
* Inventory Management
* Customer Management
* Order Tracking
* Staff Management

### Driver Module

* Delivery Tracking
* Route Navigation
* Delivery History
* Driver Dashboard

---

## 🎯 Objectives

* Improve restaurant operational efficiency.
* Provide seamless food ordering experience.
* Simplify inventory and order management.
* Enable real-time communication between customers and staff.
* Optimize food delivery processes.

---

## 🚀 Future Enhancements

* Online payment integration
* Real-time order tracking
* Mobile application support
* AI-based sales forecasting
* Advanced analytics dashboard

---

