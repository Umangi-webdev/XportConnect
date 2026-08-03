<div align="center">

# 🌍 XportConnect
### Modern B2B Export Management Platform

A full-stack MERN application that simplifies international trade by connecting **Exporters, Buyers, and Shipping Partners** on one centralized platform.

Built with ❤️ using **MongoDB, Express.js, React.js, Node.js**

![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![NodeJS](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=for-the-badge&logo=socketdotio&logoColor=white)
![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?style=for-the-badge&logo=cloudinary&logoColor=white)

</div>

---

# 📖 About

**XportConnect** is a modern B2B Export Management Platform designed to digitize and simplify international trade.

The platform enables **Exporters**, **Global Buyers**, and **Shipping Partners** to collaborate through one seamless system where they can manage products, receive orders, assign shipments, track deliveries, and communicate efficiently.

It eliminates traditional paperwork, improves transparency, and streamlines the entire export lifecycle through an intuitive web application.

---

# ✨ Key Features

## 👤 Authentication & Authorization

- Secure JWT Authentication
- Role-Based Access Control
- Exporter Dashboard
- Buyer Dashboard
- Shipper Dashboard
- Protected Routes
- Secure Password Management

---

## 📦 Product Management

- Add New Products
- Edit Existing Products
- Delete Products
- Product Categories
- Product Specifications
- Pricing Management
- Stock Quantity Management
- Multiple Product Images
- Cloudinary Image Upload

---

## 🛒 Order Management

- Buyers can send inquiries
- Place export orders
- Exporters manage incoming orders
- View complete order details
- Order history
- Order status management

---

## 🚚 Shipping Management

- Assign shipping partner
- Auto-generated Tracking Number
- Shipment Status Updates
- Delivery Timeline
- Shipping History

---

## 📍 Order Tracking

Customers can easily track shipments using unique tracking numbers.

Tracking includes:

- Pending
- Confirmed
- Processing
- Packed
- Shipped
- In Transit
- Out for Delivery
- Delivered

---

## 🏠 Address Management

- Save Multiple Addresses
- Edit Address
- Delete Address
- Default Shipping Address

---

## 🤖 AI Chat Assistant

Integrated chatbot for helping users with:

- Product Queries
- Order Assistance
- Platform Navigation
- General FAQs

---

## ☁ Image Management

Powered by **Cloudinary**

- Image Upload
- Image Optimization
- Secure Cloud Storage

---

## ⚡ Real-Time Features

Using **Socket.io**

- Instant Status Updates
- Live Shipping Updates
- Real-Time Notifications

---

# 🚀 Tech Stack

## Frontend

- React.js
- Tailwind CSS
- Shadcn UI
- React Router DOM
- Axios
- Context API

---

## Backend

- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT Authentication
- Socket.io

---

## Cloud Services

- Cloudinary

---

## AI Integration

- Groq API

---

# 📂 Project Structure

```
XportConnect-ExportManagement
│
├── frontend
│   ├── public
│   └── src
│       ├── components
│       ├── contexts
│       ├── layouts
│       ├── lib
│       ├── pages
│       ├── services
│       └── App.jsx
│
├── backend
│   ├── config
│   ├── controllers
│   ├── middlewares
│   ├── models
│   ├── routes
│   ├── utils
│   └── server.js
│
└── README.md
```

---

# ⚙ Installation

## Clone Repository

```bash
git clone https://github.com/your-username/XportConnect-ExportManagement.git

cd XportConnect-ExportManagement
```

---

## Install Frontend

```bash
cd frontend

npm install
```

---

## Install Backend

```bash
cd ../backend

npm install
```

---

# 🔑 Environment Variables

## Backend (.env)

```env
PORT=3000

MONGODB_URI=

JWT_SECRET=

CLOUDINARY_CLOUD_NAME=

CLOUDINARY_API_KEY=

CLOUDINARY_API_SECRET=

FRONTEND_URI=

VITE_GROQ_API_KEY=
```

---

## Frontend (.env)

```env
VITE_API_URL=
```

---

# ▶ Run Project

### Backend

```bash
cd backend

npm run dev
```

### Frontend

```bash
cd frontend

npm run dev
```

---

# 🌟 User Roles

## Exporter

- Manage Products
- Manage Orders
- Assign Shipping
- View Dashboard
- Track Deliveries

---

## Buyer

- Browse Products
- Send Inquiries
- Place Orders
- Track Orders
- Manage Addresses

---

## Shipping Partner

- Accept Assigned Shipments
- Update Shipment Status
- Manage Deliveries

---

# 📸 Screenshots

> Add your project screenshots here.

Example:

```
assets/

├── home.png
├── dashboard.png
├── product.png
├── tracking.png
```

```markdown
![Home](assets/home.png)

![Dashboard](assets/dashboard.png)

![Tracking](assets/tracking.png)
```

---

# 🎥 Demo Video

📺 **Watch the Project Demo:**  
👉 **[Click Here to Watch the Demo](https://www.youtube.com/watch?v=crqWGGTHnxA)**

# 🚀 Future Improvements

- Payment Gateway Integration
- Ratings & Reviews
- Export Analytics Dashboard
- Multi-language Support
- Email Notifications
- Invoice Generation
- Mobile Application
- AI Product Recommendation
- Multi-Currency Support

---

# 🤝 Contributing

Contributions are welcome!

1. Fork the repository

2. Create your feature branch

```bash
git checkout -b feature/NewFeature
```

3. Commit changes

```bash
git commit -m "Add New Feature"
```

4. Push

```bash
git push origin feature/NewFeature
```

5. Open a Pull Request

---

# 📜 License

This project is licensed under the **MIT License**.

See the `LICENSE` file for more information.

---

<div align="center">

### ⭐ If you like this project, don't forget to star the repository!

Made with ❤️ by **Umangi Patel**

</div>
