# FoodBridge

A web platform that connects food donors with NGOs, so that surplus food gets picked up instead of wasted. Built as a team project for a web technologies course.

## Features

- Donor and NGO accounts: email/password with JWT refresh tokens, plus Google sign-in (Passport)
- Donation listings with image upload (Multer)
- Real-time chat between donors and NGOs (Socket.IO)
- Email notifications and password reset (Nodemailer)

## Stack

Node.js, Express, MongoDB (Mongoose), Socket.IO, Passport, JWT.

## Run locally

```bash
npm install
cp .env.example .env   # fill in MongoDB URI, secrets and mail credentials
npm run dev            # or: npm start
```
