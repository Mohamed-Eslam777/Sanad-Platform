# Sanad Platform

Sanad (Arabic for "support") is a web platform that connects beneficiaries who need help with volunteers. The interface is in Arabic.

## Features
- Separate dashboards for beneficiaries, volunteers and admins
- Help requests from creation to confirmed completion, with nearby requests for volunteers
- Real-time chat with attachments and live notifications
- SOS alerts with location
- Reviews, identity verification and password reset by email

## Tech stack
- Frontend: React, Vite, Tailwind CSS, Leaflet, Socket.io client
- Backend: Node.js, Express, Sequelize, MySQL, Socket.io, JWT
- Redis for caching and the Socket.io adapter (optional)

## How to run
You need Node.js 22 and MySQL 8. Create an empty database first.

Backend:
```bash
cd backend
npm install
cp .env.example .env
npm run dev
```
Set the database values and `JWT_SECRET` in `.env` before `npm run dev`. The API runs on http://localhost:5000 and creates the tables in development mode.

Frontend, in a second terminal:
```bash
cd frontend
npm install
npm run dev
```
Open http://localhost:3000.

Optional admin account, after the backend has started once:
```bash
cd backend
npx sequelize-cli db:seed:all
```
The login is in `backend/src/seeders`. Change the password there before using it on a real server.

Tests need a second database named `<DB_NAME>_test`:
```bash
cd backend
npm test
```

## Author
Muhammed Maklad

## License
MIT License
