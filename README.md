# Startup Waitlist & Feature Voting Board with Smart Voting Clock

A full-stack web application that allows startups to collect early user interest, run a **time-limited feature voting session**, and notify users about the winning feature.

This project simulates how startups validate product ideas before launch by collecting user emails, running community voting, and announcing the most requested feature.

---

# 🚀 Project Overview

Before building a product, startups often want to understand **what users actually want**.

This application helps with that by providing:

1. **Waitlist registration**
2. **Feature voting**
3. **A Smart Voting Clock (time-limited voting session)**
4. **Automatic winner detection**
5. **User notification about the winning feature**

Users must first **join the waitlist**.
Once registered, they can vote on features **only while the voting clock is active**.

When the timer expires:

* Voting automatically stops
* The feature with the most votes is selected
* Users are notified about the winning feature

---

# ✨ Features

## 1️⃣ Waitlist Registration

Users can register their email to join the startup waitlist.

Features include:

* Email input form
* Duplicate email prevention
* Email validation on frontend
* Success and error feedback

---

## 2️⃣ Smart Voting Clock

The application includes a **Smart Voting Clock** which controls the voting period.

Capabilities:

* Countdown timer visible on the page
* Users can vote only while the timer is active
* Voting automatically closes when the timer reaches zero

Example UI:

```
Voting ends in: 09:42
```

---

## 3️⃣ Feature Voting Board

The application displays a list of predefined features.

Example features:

* Dark Mode
* API Access
* Mobile App
* Analytics Dashboard

Each feature includes:

* Feature title
* Current vote count
* Upvote button

---

## 4️⃣ Voting Mechanism

Users who joined the waitlist can vote for features.

When the **Upvote** button is clicked:

1. A request is sent to the backend
2. The vote count is incremented
3. The UI updates automatically

Votes are incremented using a counter rather than overwritten.

---

## 5️⃣ Dynamic Feature Ranking

Features are automatically sorted by vote count.

This ensures the **most popular feature appears at the top of the board**.

---

## 6️⃣ Voting Restrictions

Voting is allowed only when:

* The user has joined the waitlist
* The Smart Voting Clock is active

If voting has ended:

* Vote buttons are disabled
* A message is displayed

Example:

```
Voting has ended. Calculating results...
```

---

## 7️⃣ Winner Announcement

When the voting timer expires:

1. The backend calculates the feature with the highest votes
2. The result is displayed on the page

Example:

```
Winning Feature: Dark Mode 🌙
```

---

## 8️⃣ User Notification

Once the winning feature is determined, users who joined the waitlist receive a notification.

The notification may be delivered through:

* Email notification
* In-app notification

Example message:

```
Thanks for voting!

The community has selected the winning feature:

Dark Mode 🌙
```

---

# 🧱 Tech Stack

## Frontend

* Next.js (App Router)
* React
* Tailwind CSS
* Client Components for interactive features

---

## Backend

* Node.js
* Express.js
* REST API architecture

---

## Database

* MongoDB
* Mongoose ODM

---

## Deployment

* Vercel → Frontend
* Render / Railway → Backend
* MongoDB Atlas → Database

---

# 🏗️ System Architecture

```
User Browser
     │
     ▼
Next.js Frontend (Vercel)
     │
     │ API Requests
     ▼
Express Backend (Render / Railway)
     │
     ▼
MongoDB Atlas
```

---

# 📁 Project Structure

```
startup-waitlist-voting
│
├── backend
│   ├── config
│   │   └── db.js
│   │
│   ├── controllers
│   │   ├── waitlistController.js
│   │   ├── featureController.js
│   │   └── votingController.js
│   │
│   ├── models
│   │   ├── Waitlist.js
│   │   ├── Feature.js
│   │   └── VotingSession.js
│   │
│   ├── routes
│   │   ├── waitlistRoutes.js
│   │   ├── featureRoutes.js
│   │   └── votingRoutes.js
│   │
│   └── server.js
│
├── frontend
│   ├── app
│   │   └── page.tsx
│   │
│   └── components
│       ├── WaitlistForm.tsx
│       ├── VotingClock.tsx
│       ├── FeatureBoard.tsx
│       └── FeatureCard.tsx
│
└── README.md
```

---

# 🔗 API Endpoints

## Join Waitlist

```
POST /api/waitlist
```

Stores a user's email in the waitlist database.

Request:

```
{
  "email": "user@example.com"
}
```

---

## Get Features

```
GET /api/features
```

Returns the list of features sorted by vote count.

---

## Upvote Feature

```
POST /api/features/:id/upvote
```

Increments the vote counter using MongoDB `$inc`.

---

## Get Voting Status

```
GET /api/voting-status
```

Returns:

* Remaining voting time
* Whether voting is active
* Winning feature (if voting ended)

---

# 🗄️ Database Schema

## Waitlist

```
{
  _id: ObjectId,
  email: String,
  createdAt: Date
}
```

---

## Feature

```
{
  _id: ObjectId,
  title: String,
  votes: Number
}
```

---

## Voting Session

```
{
  votingStartTime: Date,
  votingEndTime: Date
}
```

---

# ⚙️ Local Development Setup

## Clone Repository

```
git clone https://github.com/yourusername/startup-waitlist-voting.git
cd startup-waitlist-voting
```

---

## Backend Setup

```
cd backend
npm install
```

Create `.env`

```
PORT=5000
MONGO_URI=your_mongodb_connection
```

Run backend server

```
npm run dev
```

---

## Frontend Setup

```
cd frontend
npm install
npm run dev
```

Open:

```
http://localhost:3000
```

---

# 🌍 Deployment

Frontend deployed on **Vercel**

Backend deployed on **Render / Railway**

Database hosted on **MongoDB Atlas**

---

# 📊 Evaluation Criteria Addressed

This project demonstrates:

* REST API design using Express
* Form submission handling
* Vote counter increment logic
* Time-based voting system
* Countdown timer implementation
* Dynamic feature ranking
* Frontend validation
* Clean UI/UX design

---

# 📈 Possible Improvements

Future enhancements could include:

* Prevent multiple votes from the same user
* Authentication for voting
* Real-time voting updates using WebSockets
* Admin dashboard for managing features
* Email automation service for notifications
* Analytics dashboard for feature popularity

