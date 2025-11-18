# Flippr Project Deployment Description

## Overview

**Flippr** is a full-stack SaaS web application featuring a modern, premium UI/UX, built with React (Vite), Node.js (Express), MongoDB Atlas, and deployed on Render (backend) and Vercel (frontend).

---

## Deployment Details

### Backend

- **Platform:** Render
- **URL:** https://flippr-task-backend-new.onrender.com
- **Tech:** Node.js, Express, MongoDB Atlas
- **Environment Variables:**
  - `MONGODB_URI`: MongoDB Atlas connection string
  - `JWT_SECRET`: Secret for JWT authentication
  - `ADMIN_USERNAME` / `ADMIN_PASSWORD`: Admin credentials
  - `NODE_ENV`: production
- **Static Files:** Images served from `/uploads` endpoint

### Frontend

- **Platform:** Vercel
- **Tech:** React (Vite), Tailwind CSS, Framer Motion, Axios
- **Environment Variable:**
  - `VITE_API_URL`: https://flippr-task-backend-new.onrender.com/api
- **API Integration:** All API calls and image URLs point to the Render backend

---

## Features

- **Landing Page:** Apple-level design, smooth gradients, animated hero, premium cards
- **Projects Section:** Dynamic grid, animated cards, API-driven
- **Clients Section:** Testimonial slider, glassmorphism, animated transitions
- **Contact Form:** Floating labels, validation, animated submit
- **Newsletter:** Gradient background, animated subscribe
- **Admin Dashboard:** CRUD for projects/clients, image upload/crop
- **Responsive:** Mobile, tablet, desktop layouts

---

## Deployment Steps

1. **Backend (Render):**
   - Connect GitHub repo
   - Set root directory to `backend`
   - Build command: `npm install`
   - Start command: `npm start`
   - Add environment variables

2. **Frontend (Vercel):**
   - Connect GitHub repo
   - Set root directory to `frontend`
   - Build command: `npm run build`
   - Output directory: `dist`
   - Add `VITE_API_URL` environment variable

3. **API Rewrites:**
   - Vercel rewrites `/api/*` and `/uploads/*` requests to Render backend

---

## Useful Links

- **Backend:** https://flippr-task-backend-new.onrender.com
- **Frontend:** (Your Vercel deployment URL)
- **GitHub Repo:** https://github.com/aryangupta1105/flippr_task

---

## How to Share

- Copy this document to Google Docs
- Share the Google Drive link with your team or stakeholders

---

Let me know if you want this as a formatted PDF or need a direct Google Docs link!
