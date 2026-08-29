# Titan TV Dashboard

## 1. Project Overview
Titan TV Dashboard is a web application for monitoring and managing [IPTV channels / users / subscriptions / analytics - pick what it does].
The dashboard provides real-time data visualization, user management, and admin controls for the Titan TV service.

**Status**: Development completed up to [Date]. Handover version: v1.0

## 2. Technologies Used
**Frontend:**
- React.js / Next.js / Vue.js [delete what you didn't use]
- TailwindCSS / Material UI
- Axios for API calls
- Chart.js / Recharts for analytics

**Backend:**
- Node.js + Express.js / Django / Laravel [delete what you didn't use]
- REST API
- JWT Authentication

**Database:**
- MongoDB / MySQL / PostgreSQL

**Deployment:**
- Docker
- Nginx
- Hosted on [AWS / VPS / cPanel]

**Other:**
- Git & GitHub for version control

## 3. Project Structure
├── /client # Frontend code
├── /server # Backend API
├── /database # DB schemas and migrations
├──.env.example # Environment variables template
└── README.md


## 4. How to Run the Project Locally

### Step 1: Prerequisites
Install: Node.js v18+, [Database], Git

### Step 2: Clone & Install
```bash
git clone [repo-link]
cd titan-tv-dashboard
npm install # in both /client and /server


# Terminal 1 - Backend
cd server
npm run dev

# Terminal 2 - Frontend
cd client
npm run dev

