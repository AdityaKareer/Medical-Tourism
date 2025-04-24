# Medical Tourism Platform

A full-stack platform for international patients to find hospitals and doctors, compare treatments and book appointments.

**Status:** work in progress. The data model and most API routes are in place; the auth route and frontend wiring are still being built.

## Stack

- **Backend:** Node.js, Express, MongoDB (Mongoose), JWT auth
- **Frontend:** React 19, Vite

## What's here

- **Data model:** users, patients, doctors, hospitals, appointments, reviews, FAQs and analytics (`backend/src/models`)
- **API:** REST routes for hospitals, patients, appointments, reviews, FAQs and analytics (`backend/src/routes`)
- **Frontend pages:** home, hospitals, doctors, treatments, login and register (`frontend/src/pages`)

## Run locally

```bash
# Backend
cd backend
cp .env.example .env     # then set MONGODB_URI and JWT_SECRET
npm install
node src/app.js

# Frontend
cd frontend
npm install
npm run dev
```
