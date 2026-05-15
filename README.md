# Chat App

A real-time chat application built with Node.js, Express, Socket.io, and MongoDB.

## Features
- Real-time messaging using Socket.io
- Multiple Chat Rooms
- User Authentication (JWT & bcrypt)
- MongoDB integration to store users and messages

## Setup

1. Install dependencies:
   ```bash
   npm install
   ```

2. Create a `.env` file based on the provided variables (or just use the one already present).
   ```env
   MONGO_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret
   PORT=3000
   ```

3. Start the server:
   ```bash
   npm start
   ```

4. Open `http://localhost:3000` in your browser.
