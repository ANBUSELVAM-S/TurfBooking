<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://ai.google.dev/static/site-assets/images/share-ais-513315318.png" />
</div>

# TurfMate Turf Booking Management

React, Tailwind CSS v4, Express, and MongoDB application for turf discovery and booking.

## Run Locally

**Prerequisites:** Node.js 20+ and MongoDB 6+ (local or hosted)


1. Install dependencies: `npm install`
2. Copy `.env.example` to `.env` and set `MONGODB_URI`, `MONGODB_DB_NAME`, and `JWT_SECRET`.
3. Start development: `npm run dev`
4. Build production assets and the server: `npm run build`
5. Start the production server: `npm start`

Frontend source is in `frontend/src`, and Express/MongoDB source is in `backend`.

The default MongoDB settings use `mongodb://127.0.0.1:27017` and the `turfmate` database. The first successful connection creates indexes and seeds demo data idempotently. Demo accounts use the password `password123`.

If MongoDB is unavailable, startup logs the connection error and the health/frontend server can still start; API data requests will report the database error until MongoDB is available.
