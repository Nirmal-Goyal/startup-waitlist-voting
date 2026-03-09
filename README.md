# Startup Waitlist & Feature Voting Board

A full-stack web application that allows startups to collect early user interest through a waitlist and prioritize product features using a public voting board.

This project demonstrates form handling, REST API design, data aggregation, and dynamic UI updates using a modern full-stack JavaScript stack.

---

## 🚀 Project Overview

Startups often launch landing pages before their product is ready in order to:

* Collect emails of interested users
* Validate demand
* Identify which features users want most

This application solves that by providing:

1. **Waitlist registration**
2. **Feature voting system**
3. **Dynamic ranking of features based on votes**

---

## ✨ Features

### Waitlist Registration

* Users can submit their email to join the waitlist
* Duplicate email prevention
* Basic frontend email validation
* Success and error feedback

### Feature Voting

* Displays a list of upcoming product features
* Each feature has an **Upvote** button
* Votes are stored in the database

### Dynamic Sorting

* Features automatically reorder based on vote count
* Highest voted feature appears at the top

### Spam Prevention

* Upvote button disables while the API request is processing
* Prevents multiple rapid votes

### Clean Startup UI

* Landing page style layout
* Responsive design
* Minimal and modern interface

---

## 🧱 Tech Stack

### Frontend

* **Next.js (App Router)**
* **React**
* **Tailwind CSS**
* Client Components for interactive features

### Backend

* **Node.js**
* **Express.js**
* REST API architecture

### Database

* **MongoDB (MongoDB Atlas)**
* Mongoose ODM

### Deployment

* **Vercel** – Frontend
* **Render** – Backend
* **MongoDB Atlas** – Database

---

## 🏗️ System Architecture

```
User Browser
     │
     ▼
Next.js Frontend (Vercel)
     │
     │ API Requests
     ▼
Express Backend (Render)
     │
     ▼
MongoDB Atlas
```

---

## 📁 Project Structure

```
startup-waitlist-voting
│
├── backend
│   ├── config
│   │   └── db.js
│   │
│   ├── controllers
│   │   ├── waitlistController.js
│   │   └── featureController.js
│   │
│   ├── models
│   │   ├── Waitlist.js
│   │   └── Feature.js
│   │
│   ├── routes
│   │   ├── waitlistRoutes.js
│   │   └── featureRoutes.js
│   │
│   └── server.js
│
├── frontend
│   ├── app
│   │   └── page.tsx
│   │
│   └── components
│       ├── WaitlistForm.tsx
│       ├── FeatureBoard.tsx
│       └── FeatureCard.tsx
│
└── README.md
```

---

## 🔗 API Endpoints

### Join Waitlist

```
POST /api/waitlist
```

Request body

```
{
  "email": "user@example.com"
}
```

---

### Get Feature List

```
GET /api/features
```

Returns features sorted by votes.

---

### Upvote Feature

```
POST /api/features/:id/upvote
```

Increments vote count using MongoDB `$inc`.

---

## 🗄️ Database Schema

### Waitlist

```
{
  _id: ObjectId,
  email: String,
  createdAt: Date
}
```

### Feature

```
{
  _id: ObjectId,
  title: String,
  votes: Number
}
```

---

## ⚙️ Local Development Setup

### 1️⃣ Clone Repository

```
git clone https://github.com/yourusername/startup-waitlist-voting.git
cd startup-waitlist-voting
```

---

### 2️⃣ Backend Setup

```
cd backend
npm install
```

Create `.env`

```
PORT=5000
MONGO_URI=your_mongodb_connection_string
```

Run server

```
npm run dev
```

---

### 3️⃣ Frontend Setup

```
cd frontend
npm install
npm run dev
```

Open

```
http://localhost:3000
```

---

## 🌍 Deployment

### Frontend

Deployed on **Vercel**

### Backend

Deployed on **Render**

### Database

Hosted on **MongoDB Atlas**

---

## 📊 Evaluation Criteria Addressed

This project fulfills the following requirements:

* REST API design using Express
* Form submission handling
* Counter increment logic (`$inc`)
* Dynamic sorting of features
* Next.js client-side interactivity
* Loading states for API calls
* Email validation
* Clean UI for startup landing page

---

## 📈 Possible Improvements

Future enhancements could include:

* Prevent multiple votes from the same user
* Authentication system
* Feature request submissions
* Admin dashboard for managing features
* Email confirmation for waitlist
