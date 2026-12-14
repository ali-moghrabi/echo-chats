# Echo Chats

A real-time chat app with friends, communities and live presence, built on React, Express and Socket.IO.

## Features

- **Real-time messaging:** messages arrive instantly over WebSockets (Socket.IO)
- **Online presence:** see which friends are online right now
- **Read receipts:** chats track which messages have been read
- **Community search:** find other users and send them friend requests
- **Friend requests:** accept or decline them, delivered live
- **Profiles and settings:** view profiles and manage your account

## Security

- JWT authentication in httpOnly cookies, passwords hashed with bcrypt
- Rate limiting and bot protection with Arcjet
- Secure HTTP headers with Helmet, CORS rules and request validation with express-validator

## Tech stack

| Part | Stack |
|---|---|
| Front end (`frontend/`) | React, TypeScript, Vite, Tailwind CSS, Radix UI, React Query, React Hook Form, Zod, Socket.IO client |
| Back end (`backend/`) | Node.js, Express, TypeScript, MongoDB (Mongoose), Socket.IO, Arcjet |

## Architecture

```
frontend (React)  ──REST──>   backend (Express)  ──>  MongoDB
                  <──WS───>   Socket.IO server
```

REST handles accounts, chats, friends and communities. A Socket.IO connection pushes new messages, friend requests and online status to each user as they happen.

## Run it locally

```bash
# Back end
cd backend
npm install
npm run dev

# Front end
cd frontend
npm install
npm run dev
```

The back end reads its settings from a local `.env` file (MongoDB connection, JWT secret, Arcjet key and the allowed front-end origin). Never commit this file.

## Author

Built by [Ali Moghrabi](https://github.com/ali-moghrabi). Portfolio: [moghrabi.space](https://www.moghrabi.space)
