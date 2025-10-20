# Chat App (MERN + WebRTC + AI)

This repository hosts a full-stack chat platform composed of a Node.js/Express backend and a Vite/React frontend. The application delivers real-time messaging, WebRTC-based calling, and an integrated AI assistant powered by the Upstage Solar Pro model. It is designed for deployment with the backend hosted separately from the frontend (e.g., Render + Vercel) while sharing a MongoDB Atlas database and Cloudinary for asset storage.

---

## Key Features

- **Real-time chat** with Socket.IO, message typing indicators, read alerts, and infinite scroll history.
- **WebRTC calling** for voice/video sessions with custom dialogs, call state management, and graceful cleanup logic.
- **AI companion** (“Binod”) using the Upstage Solar Pro model through the OpenAI-compatible API surface.
- **Friend & group management** including requests, custom group creation, member management, and notifications.
- **Media sharing** with Cloudinary-backed upload flow for files and attachments.
- **Secure auth** via HTTP-only SameSite=None cookies; JWT-based sessions persisted across tabs.
- **Admin tooling** for seeding default data and managing users/chats.

---

## Tech Stack

| Layer      | Technologies |
|------------|--------------|
| Frontend   | React 18, Vite, React Router, Redux Toolkit Query, MUI, Socket.IO client |
| Backend    | Node.js 18+, Express, Socket.IO, MongoDB (Mongoose), Multer, Cloudinary, bcrypt |
| Realtime   | Socket.IO namespaces & events for chat/call signaling |
| AI Service | Upstage Solar Pro (OpenAI-compatible SDK) |
| Calling    | Native WebRTC APIs + custom context/providers |
| File Store | Cloudinary |

---

## Architecture Overview

```
Frontend (Vercel/Local)
  ├─ React SPA served by Vite
  ├─ Consumes REST APIs (axios withCredentials)
  └─ Connects to Socket.IO for chat/call events

Backend (Render/Local)
  ├─ Express REST API (JWT via secure cookies)
  ├─ Socket.IO server (chat + WebRTC signaling)
  ├─ AI service proxy (Upstage Solar Pro)
  └─ MongoDB Atlas + Cloudinary integrations
```

Socket events such as `NEW_MESSAGE`, `NEW_MESSAGE_ALERT`, `REFETCH_CHATS`, and call-specific events keep the UI in sync without full-page reloads. WebRTC state is managed via dedicated React contexts (`WebRTCContext`, `CallContext`) that coordinate peer connections, media tracks, and dialog presentation.

---

## Prerequisites

- Node.js **18.x or newer**
- npm **9.x or newer**
- MongoDB Atlas cluster (or local instance)
- Cloudinary account for asset uploads
- Upstage API key (for the Solar Pro model)
- Stream.io credentials (optional but required for video token generation code paths)

---

## Environment Variables

Create separate `.env` files for the backend and frontend. **Never commit actual secrets.**

### Backend (`Backend/.env`)

```
PORT=3000
NODE_ENV=development
MONGO_URI=
JWT_SECRET=
CLIENT_URL=http://localhost:5173

# Cloudinary
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

# AI / Upstage
UPSTAGE_API_KEY=
AI_BOT_NAME=Binod

# Stream (video token helper)
STREAM_API_KEY=
STREAM_API_SECRET=

# Optional admin helpers
ADMIN_SECRET_KEY=
```

### Frontend (`Frontend/.env`)

```
VITE_SERVER=http://localhost:3000
```

The frontend reads `VITE_SERVER` via `src/constants/config.js` to derive the Socket.IO endpoint and REST base URL.

---

## Local Development

### 1. Install Dependencies

```bash
# Backend
cd Backend
npm install

# Frontend
cd ../Frontend
npm install
```

### 2. Seed Sample Data (optional)

From `Backend/`, run:

```bash
npm run seed
```

This script provisions example users/chats for quick testing.

### 3. Start Servers

```bash
# Terminal 1 - backend
cd Backend
npm run dev

# Terminal 2 - frontend
cd Frontend
npm run dev
```

Visit `http://localhost:5173` to load the React app. The client will communicate with the backend at `http://localhost:3000` for API and Socket.IO.

---

## Deployment Notes

- **Backend:** suitable for Render, Railway, or any Node-compatible platform. Ensure environment variables are set and persistent storage (MongoDB/Cloudinary) is reachable. Socket.IO requires WebSocket support.
- **Frontend:** optimized for Vercel/Netlify. Update `VITE_SERVER` (build-time) to match your deployed backend base URL. For Vercel, set this under project environment variables before building.
- **Cookies:** Production hosting on different domains necessitates browsers allowing third-party cookies; consider consolidating under a shared domain or switching to Bearer-token auth for cross-site deployments.
- **SSL:** WebRTC and cookie settings require HTTPS in production.

---

## Troubleshooting

- **Login loops / 401 after login:** Modern browsers block `SameSite=None` cookies in third-party contexts. Host frontend and backend under the same domain or switch to token-based auth headers.
- **WebRTC call failures:** Confirm both peers grant media permissions, ensure TURN/STUN (if needed) is configured, and verify that sockets reach the `WEBRTC_OFFER`/`WEBRTC_ANSWER` events (check browser console logs).
- **AI assistant silent:** Verify `UPSTAGE_API_KEY` is set and active. Rate limits return friendly fallback messages; monitor backend logs for 401/429 errors.
- **Cloudinary uploads failing:** Ensure API credentials are valid and that request payloads keep files under configured limits (5 attachments per message).

---

## Project Structure

```
Backend/
  app.js                 # Express app + Socket.IO server
  routes/                # REST endpoints (chat, user, admin, etc.)
  controllers/           # Request handlers
  models/                # Mongoose schemas (User, Chat, Message, Call, Request)
  services/aiService-upstage.js  # AI integration
  utils/                 # Helpers (token, Cloudinary, socket emitters)
  middlewares/           # Auth, error handling, multer config
  seeders/               # Scripts to populate initial data

Frontend/
  src/
    App.jsx / main.jsx   # Vite entry points
    socket.jsx           # Socket.IO provider
    context/             # React contexts (WebRTC, Call, Theme)
    components/          # Layout, dialogs, chat UI, loaders
    redux/               # Store, reducers, RTK Query endpoints
    constants/           # Config, color palette, events definition
    hooks/               # Shared hooks (errors, sockets, async mutations)
```

---

## Contributing

1. Fork and clone the repository.
2. Create a feature branch (`git checkout -b feature/my-feature`).
3. Install dependencies in both `Backend/` and `Frontend/`.
4. Commit descriptive changes and open a pull request against `main`.

---

## License

This project currently has no explicit license. If you plan to reuse or distribute it, add an appropriate license file or obtain permission from the repository owner.

---

**Maintainers:** Palenzo & contributors.
