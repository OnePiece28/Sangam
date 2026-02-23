# 🎓 Sangam – Alumni Management Platform

**Sangam** is a platform to manage and connect alumni for institutions — helping track alumni data, enable networking, events, and manage alumni-related activities via a modern web interface.

---

## 🧑‍💼 What is Sangam?

Sangam is built to simplify and streamline alumni-management for colleges/universities:

- Centralized alumni data (profiles, batches, graduation year, current status, contact info)  
- Alumni networking features: ability to view, search, and connect with other alumni  
- Event and reunion management (planned feature — can be extended)  
- Easy backend admin for alumni registration, verification, updates  
- Secure authentication and authorization for alumni & admin  

Use-case: alumni-office, students, batch-coordinators, colleges/universities, alumni associations.

---

## 🛠 Tech Stack

| Layer / Aspect | Tech Used / Idea |
|----------------|------------------|
| Backend / API  | Node.js, Express.js |
| Database       | MongoDB (or configured DB) |
| Authentication / Auth | JWT / secure session (if implemented) |
| Frontend / UI  | (If any front-end exists — React / HTML / CSS / etc) |
| Deployment / Hosting | (Your environment — e.g. Heroku, Vercel, Render, Docker, etc) |

*(Note: adapt as per your actual implementation in this repo)*

---

## ✅ Features (Planned / Implemented)

- Alumni registration & profile data storage  
- Alumni login / authentication  
- Alumni data retrieval / search (by year, name, batch etc.)  
- Admin controls to manage records (approve, update, delete)  
- Alumni directory / listing to browse all alumni  
- Support for future extensions: events, job-board, networking, alumni messaging  

---

## 🚀 Getting Started — Installation & Setup

> Setup instructions for local development / testing

```bash
# Clone the repository
git clone https://github.com/Gopal562004/clean_sangam.git
cd clean_sangam

# Install dependencies
npm install       # or yarn install

# Setup environment variables
# Create a `.env` file in root (if needed) with values like:
#   PORT=5000
#   MONGO_URI=your_mongo_connection_string
#   JWT_SECRET=your_jwt_secret
#   ...

# Start the server (or front + back if separate)
npm run dev       # or as per your start script
