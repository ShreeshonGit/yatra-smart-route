<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:e65100,50:ff9800,100:e65100&height=220&section=header&text=Saral%20Yatra&fontSize=80&fontColor=FFFFFF&fontAlignY=38&desc=Bus%20Booking%20Made%20Simple&descAlignY=60&descColor=ffffff&descSize=20" width="100%"/>

*A full-stack platform for booking bus tickets and managing routes, with separate experiences for passengers and transport authorities.*

<p>
  <a href="https://react.dev/"><img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" /></a>
  <a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" /></a>
  <a href="https://tailwindcss.com/"><img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind" /></a>
  <a href="https://fastapi.tiangolo.com/"><img src="https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi" alt="FastAPI" /></a>
  <a href="https://www.mysql.com/"><img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" /></a>
</p>

</div>

---

### 💡 Why I Built This
Almost everyone has used a bus booking app, so I wanted to build one end to end: two kinds of users, real data, and a backend that connects it all.

---

### 🚀 Key Features

*   **🎟️ Passenger Module**: Search routes and book tickets.
*   **🏢 Authority Module**: Manage buses, routes and bookings from one place.
*   **🗄️ Persistent Data**: Bookings and routes are stored in MySQL.
*   **📱 Responsive UI**: Works on desktop and mobile.


---

### 🛠️ Architecture

1.  **Frontend (React + TypeScript)**: Booking screens and the authority dashboard.
2.  **Backend (FastAPI)**: REST API for routes, buses and bookings.
3.  **Database (MySQL)**: Stores users, routes, buses and bookings.

---

### 📦 Getting Started

#### 1. Backend
```bash
cd [backend]
python -m venv venv
source venv/bin/activate  # venv\Scripts\activate on Windows
pip install -r requirements.txt

# Add database details to .env
DB_HOST=localhost
DB_USER=your_user
DB_PASSWORD=your_password
DB_NAME=[database_name]

uvicorn main:app --reload
```

#### 2. Frontend
```bash
cd [frontend]
npm install
npm run dev
```
*Open `http://localhost:5173` (or the port shown in your terminal).*

---

### 📂 Project Structure

```text
├── [frontend/]     # React + TypeScript + Tailwind app
├── [backend/]      # FastAPI server and database logic
├── [database/]     # SQL schema (if you have one)
└── README.md
```

---



<div align="center">
  <p>Built to make bus travel booking simpler.</p>
</div>
