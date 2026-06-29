# FlightFinder# ✈️ FlightFinder — Flight Booking App (MERN Stack)

A full-stack flight ticket booking web application built with the MERN stack. It allows users to search and book flights, while admins and flight operators can manage flights and bookings through dedicated dashboards.

---

## 🚀 Features

### 👤 User
- Register & Login with secure authentication
- Search flights by departure city, destination, and journey date
- Book flights with passenger details and seat class selection
- View current and past bookings
- Cancel booked tickets

### 🛠️ Flight Operator
- Login to a dedicated operator dashboard
- Add new flight routes
- View and manage flight listings and bookings

### 👑 Admin
- Admin dashboard with overview of users, bookings, and flights
- Approve or manage flight operator accounts
- View all users, bookings, and flights

---

## 🛠️ Tech Stack

**Frontend:**
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-5A29E4?style=flat&logo=axios&logoColor=white)

**Backend:**
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat&logo=express&logoColor=white)

**Database:**
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=flat&logo=mongodb&logoColor=white)
![Mongoose](https://img.shields.io/badge/Mongoose-880000?style=flat&logoColor=white)

**Security:**
![bcrypt](https://img.shields.io/badge/bcrypt-003A70?style=flat&logoColor=white)

---

## 📁 Project Structure
FlightFinderApp/

├── client/                  # React frontend

│   └── src/

│       ├── components/      # Reusable UI components

│       ├── pages/           # All pages (Landing, Booking, Admin, etc.)

│       ├── context/         # Global state (Auth, Booking context)

│       ├── styles/          # CSS files

│       └── RouteProtectors/ # Protected route components

└── server/                  # Node.js + Express backend

├── index.js             # Server entry point & API routes

└── schemas.js           # Mongoose schemas (User, Flight, Booking)

---

## 🗄️ Database Schemas

| Schema | Fields |
|--------|--------|
| **User** | username, email, password, usertype, approval |
| **Flight** | flightName, flightId, origin, destination, departureTime, arrivalTime, basePrice, totalSeats |
| **Booking** | user, flight, flightName, departure, destination, passengers, seatClass, journeyDate, totalPrice, bookingStatus |

---

## ⚙️ Prerequisites

- Node.js & npm
- MongoDB (local or MongoDB Atlas)
- Git

---

## 🏃 Getting Started

### 1. Clone the repository

git clone https://github.com/balakrishna0457/FlightFinder.git

cd FlightFinder

### 2. Install server dependencies
cd server

npm install

### 3. Install client dependencies
cd ../client

npm install

### 4. Configure environment
Create a `.env` file in the server folder:
MONGO_URI=mongodb://localhost:27017/FlightBookingMERN

PORT=6001

### 5. Run the app

Start backend:
cd server

npm start

Start frontend:
cd client

npm start

### 6. Access the app
- Frontend: `http://localhost:3000`
- Backend API: `http://localhost:6001`

---

## 👥 User Roles

| Role | Access |
|------|--------|
| Customer | Search flights, book tickets, view/cancel bookings |
| Flight Operator | Add flights, manage routes and bookings |
| Admin | Full access — manage users, operators, flights, bookings |

---

## 📬 Contact

| Platform | Link |
|----------|------|
| 📧 Email | [eligantibalakrishna@gmail.com](mailto:eligantibalakrishna@gmail.com) |
| 💼 LinkedIn | [bala-krishna-link0457](https://linkedin.com/in/bala-krishna-link0457) |
| 🐙 GitHub | [balakrishna0457](https://github.com/balakrishna0457) |

---

⭐ *If you found this project helpful, please star the repository!*
