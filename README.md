# MyChatApp

> A real-time chat application built from a React client to a Node.js API, with live presence, image messages, and an optional AI conversation partner.

**React · Vite · Zustand · Node.js · Express · MongoDB · Socket.IO**

## Product overview

MyChatApp supports account creation and login, contact discovery, one-to-one conversations, live message delivery, online-user presence, profile updates, and text or image messages. The app also creates a built-in assistant named **Nova**; Gemini replies are enabled when `GEMINI_API_KEY` is configured.

## System design

```mermaid
flowchart LR
  Browser[React + Vite client]
  Auth[Zustand auth and chat stores]
  API[Express REST API]
  Socket[Socket.IO realtime server]
  DB[(MongoDB via Mongoose)]
  Media[Cloudinary]
  Gemini[Gemini API]
  Browser --> Auth
  Auth -->|HTTP with auth cookie| API
  Auth <-->|authenticated socket| Socket
  API --> DB
  API -->|upload message images| Media
  API -->|emit new message / presence| Socket
  API -->|Nova conversation| Gemini
```

### Message flow

1. The client loads conversation history through the protected messages API.
2. Sending a text or image creates a message through Express; image payloads are uploaded to Cloudinary.
3. The message is stored in MongoDB, then the server emits `newMessage` to the recipient's active Socket.IO connection.
4. Messages sent to Nova are passed to Gemini when a key is configured, and the reply is saved and emitted through the same message flow.

Authentication uses an HTTP-only JWT cookie for API and Socket.IO requests. The Express routes and socket middleware validate the current user before protected operations.

## Repository structure

```text
.
├── backend/
│   └── src/
│       ├── controllers/     # Auth and message request handling
│       ├── lib/             # MongoDB, Socket.IO, Cloudinary, Arcjet, Nova
│       ├── middleware/      # Authentication and request protection
│       ├── models/          # User and Message documents
│       ├── routes/          # /api/auth and /api/messages
│       └── server.js        # Express and HTTP server entry point
├── frontend/
│   └── src/
│       ├── components/      # Chat, contacts, profile, and shared UI
│       ├── lib/             # Axios API client
│       ├── pages/           # ChatPage, LoginPage, SignUpPage
│       ├── store/           # Auth/socket state and chat/message state
│       ├── App.jsx          # Auth-aware routes
│       └── main.jsx         # React entry point
└── package.json             # Root build and start scripts
```

## Main API routes

| Method | Route | Purpose |
| --- | --- | --- |
| `POST` | `/api/auth/signup` | Create an account |
| `POST` | `/api/auth/login` | Start an authenticated session |
| `POST` | `/api/auth/logout` | Clear the session |
| `PUT` | `/api/auth/update-profile` | Update the signed-in user's profile |
| `GET` | `/api/auth/check` | Restore the current session |
| `GET` | `/api/messages/contacts` | List chat contacts |
| `GET` | `/api/messages/chats` | List existing chat partners |
| `GET` | `/api/messages/:id` | Load a conversation with a user |
| `POST` | `/api/messages/send/:id` | Send a text or image message |

## Run locally

**Requirements:** Node.js 20+, npm, and a MongoDB database. Cloudinary credentials are needed for image uploads. A Gemini API key is optional and enables Nova's generated replies.

The development client calls `http://localhost:3000/api`, so run the backend on port `3000` and set `CLIENT_URL` to the Vite origin.

Create `backend/.env`:

```env
PORT=3000
MONGO_URL=your_mongodb_connection_string
JWT_SECRET=choose_a_long_random_secret
CLIENT_URL=http://localhost:5173
ARCJET_KEY=your_arcjet_key
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
GEMINI_API_KEY=your_gemini_api_key
```

Keep real credentials out of Git. `GEMINI_API_KEY` may be omitted when you do not want Gemini replies.

Terminal 1 — backend:

```bash
cd backend
npm install
npm run dev
```

Terminal 2 — frontend:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL printed by Vite.

## Scripts

- Root: `npm run build`, `npm start`
- Backend: `npm run dev`, `npm start`
- Frontend: `npm run dev`, `npm run build`, `npm run lint`, `npm run preview`

## Integrations

- **MongoDB / Mongoose:** users and messages
- **Socket.IO:** online presence and live message delivery
- **Cloudinary:** uploaded message images
- **Gemini:** optional Nova replies
- **Arcjet:** request protection on API routes