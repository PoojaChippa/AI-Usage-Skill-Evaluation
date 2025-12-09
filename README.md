# ⏱ TimeFlow – (AI-Powered Daily Time Tracking & Analytics)

A 24-hour (1440 minutes) _time tracking web app_ built with _HTML/CSS/JavaScript + Firebase (Auth + Firestore)_.
Log your daily activities, track productivity patterns, and visualise everything through an elegant analytics dashboard.

---

## Live Demo

> _Live App:_ https://poojachippa.github.io/AI-Usage-Skill-Evaluation/

---

## Video Walkthrough

> Google Drive link : https://drive.google.com/file/d/1otRqndPrwLPHJR8Nl80kvEQolRSAIVUU/view?usp=sharing

## Tech Stack

- _Frontend:_ HTML, CSS, Vanilla JavaScript (DOM-based)
- _Backend:_ Firebase Authentication + Firestore Database
- _Charts:_ Chart.js (CDN)
- _Hosting:_ GitHub Pages
- _AI Tools:_ ChatGPT: for UI generation, bug fixing, documentation

---

## Features

- 🔐 _Firebase Authentication_

  - Email/Password login
  - Google Sign-In

- 📝 _Daily Activity Logging_

  - Name, category, duration (minutes)
  - Enforces _total ≤ 1440 minutes_

- Edit & 🗑 Delete entries
- 📊 _Analytics Dashboard_

  - Time per category (Pie Chart)
  - Activity durations (Bar Chart)
  - Daily summary stats

- _No Data Available Screen_
- Fully responsive UI

---

## How to Run the Project Locally (Run Locally)

### 1️ Clone the Repository

bash
git clone https://github.com/PoojaChippa/AI-Usage-Skill-Evaluation.git
cd AI-Usage-Skill-Evaluation

---

### 2️ Add Your Firebase Config

Inside:

/js/firebaseConfig.js

const firebaseConfig = {
apiKey: "AIzaSyBV4cl0ESnPCR2EtQQuT6TDQB6zvw6KiUE",
authDomain: "time-tracking-web-applic-f14cc.firebaseapp.com",
projectId: "time-tracking-web-applic-f14cc",
storageBucket: "time-tracking-web-applic-f14cc.firebasestorage.app",
messagingSenderId: "151114071786",
appId: "1:151114071786:web:6eb5eb5be6ab9decfd2193",
};

---

### 3️ Enable Firebase Authentication

In Firebase Console:

1. Go to _Authentication → Sign-in methods_
2. Enable:

   - ✔ Email/Password
   - ✔ Google (optional)

---

### 4️ Start the Project

Use _VS Code Live Server_:

1. Right-click index.html
2. Select _Open with Live Server_

App will open at:

http://127.0.0.1:5500/AI-Usage-Skill-Evaluation/index.html

---

---

## Deployment (GitHub Pages)

https://poojachippa.github.io/AI-Usage-Skill-Evaluation/

---

## Screenshots (Recommended)

assets/login page.jpg
assets/dashboard page.jpg

---

## How AI Helped

AI tools assisted with:

- Designing UI layout & color themes
- Writing boilerplate code for firebase auth and firestore
- Debugging Firebase authentication and errors
- Writing helper functions or documentation.
- Improving UX and flow logic

---

## Future Improvements

- Weekly / monthly analytics
- Export data (CSV / PDF)
- Dark mode
- Smart AI-based productivity insights
- Multi-device sync UI
- Voice input for logging

---
