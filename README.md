# 🍜 Zingato: Full-Stack Food Delivery Application (MERN Stack)

## Overview
Zingato is a complete, real-time food ordering and delivery platform designed and built using the MERN stack (MongoDB, Express.js, React.js, Node.js). This project is structured as three interconnected applications: a public-facing **Client**, a secure **Admin Panel**, and a robust **RESTful API Backend**.

It demonstrates full-stack proficiency, including user authentication, persistent cart management, secure payment integration, and file handling for product images.

## 🚀 Features

### General
* **MERN Stack**: Modern, scalable architecture.
* **User Authentication**: Secure Login/Registration using JWT.
* **Persistent Cart**: Cart items are saved to the MongoDB database, persisting across user sessions.
* **Order Tracking**: Users can view the real-time status of their orders ("Food Processing," "Out for delivery," "Delivered").

### Client (`Zingato` folder)
* Intuitive and responsive user interface for browsing the menu.
* Category-based filtering of food items.
* Detailed cart and checkout process.
* **Stripe Payment Integration** for secure transactions.

### Backend (`backened` folder)
* **Secure API Endpoints** for Food, User, Cart, and Orders.
* **MongoDB/Mongoose** for data storage.
* **JWT Middleware** for protected routes.
* **Password Hashing** using `bcrypt` (salt factor 10) for maximum security.
* **Multer** integration for handling image uploads.

### Admin Panel (`admin` folder)
* Dedicated interface for managing the food business.
* Add, list, and remove food items (including file cleanup of images using `fs`).
* View all customer orders and update their delivery status.

## ⚙️ Technologies Used

| Category | Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend** | React.js | Client-side UI library (built with Vite) |
| **State Management** | React Context API | Global state management for user data, cart, and token |
| **Backend** | Node.js / Express.js | Server-side runtime and web framework |
| **Database** | MongoDB / Mongoose | NoSQL database and Object Data Modeling (ODM) |
| **Authentication** | JSON Web Tokens (JWT) / bcrypt | Secure session management and password hashing |
| **Payments** | Stripe | Payment gateway integration |
| **File Handling** | Multer / fs | Image uploads and deletion from the server |

## 🛠️ Installation and Setup

### Prerequisites
* Node.js (v18+)
* MongoDB (Local or MongoDB Atlas)
* Stripe Account (for API keys)

### 1. Backend Setup

1.  Navigate to the backend directory:
    ```bash
    cd backened
    ```
2.  Install dependencies:
    ```bash
    npm install
    ```
3.  Create a `.env` file in the `backened` folder with your credentials:
    ```
    # .env file content
    MONGO_URI=YOUR_MONGO_DB_CONNECTION_STRING
    PORT=4000
    JWT_SECRET=YOUR_RANDOM_SECRET_KEY
    STRIPE_SECRET_KEY=sk_test_YOUR_STRIPE_SECRET_KEY
    STRIPE_SUCCESS_URL=http://localhost:5173/verify
    STRIPE_CANCEL_URL=http://localhost:5173/verify
    ```
4.  Run the backend server:
    ```bash
    node server.js
    # or using nodemon: nodemon server.js
    ```
    The server should start on the specified port (e.g., `http://localhost:4000`).

### 2. Client (Customer Frontend) Setup

1.  Navigate to the frontend directory:
    ```bash
    cd ../Zingato
    ```
2.  Install dependencies:
    ```bash
    npm install
    ```
3.  Ensure the API base URL is correctly set (e.g., to `http://localhost:4000`) in the `Zingato/src/context/storeContext.jsx` file.
4.  Start the client application:
    ```bash
    npm run dev
    ```
    The client will typically start at `http://localhost:5173`.

### 3. Admin Panel Setup

1.  Navigate to the admin directory:
    ```bash
    cd ../admin
    ```
2.  Install dependencies:
    ```bash
    npm install
    ```
3.  Ensure the API base URL is correctly set (e.g., to `http://localhost:4000`) within the admin components (like `admin/src/pages/Add/Add.jsx`).
4.  Start the admin application:
    ```bash
    npm run dev
    ```
    The admin panel will typically start on a separate port (e.g., `http://localhost:5174`).

## 🤝 Contribution

This project is a personal portfolio piece. If you have suggestions or bug reports, please open an issue!

## 📄 License

This project is open-source. (Specify your license here, e.g., MIT, if applicable).

<img width="1917" height="955" alt="Screenshot 2026-02-26 152408" src="https://github.com/user-attachments/assets/a13bcc6e-ca7b-4547-9ea2-6fefebb6c0a7" />
<img width="1790" height="896" alt="Screenshot 2026-02-26 152446" src="https://github.com/user-attachments/assets/9dc6e7d6-3034-44b4-a43a-2ca6ef11ff1a" />
<img width="1920" height="1080" alt="Screenshot (85)" src="https://github.com/user-attachments/assets/65529851-c043-4ab0-8afb-cc70f12018cf" />
<img width="1920" height="1080" alt="Screenshot (86)" src="https://github.com/user-attachments/assets/d44572b2-51f3-40be-9d1d-dfa2c6b0ca86" />

