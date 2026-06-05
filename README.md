# CollabNotes — AI-Powered Collaborative Notes

<p align="center">
  <img src="https://img.shields.io/badge/React-18.2-blue?logo=react&style=flat-square" alt="React">
  <img src="https://img.shields.io/badge/Node.js-Express-green?logo=node.js&style=flat-square" alt="Node.js">
  <img src="https://img.shields.io/badge/Socket.io-Real--time-purple?logo=socket.io&style=flat-square" alt="Socket.io">
  <img src="https://img.shields.io/badge/Llama-4-AI-orange?logo=nvidia&style=flat-square" alt="Llama AI">
  <img src="https://img.shields.io/badge/MongoDB-Database-brightgreen?logo=mongodb&style=flat-square" alt="MongoDB">
</p>

<p align="center">
  <a href="https://realtime-notes-ai.vercel.app">🌐 Live Demo</a>
  ·
  <a href="#-features">Features</a>
  ·
  <a href="#-tech-stack">Tech Stack</a>
  ·
  <a href="#-architecture">Architecture</a>
  ·
  <a href="#-getting-started">Setup</a>
</p>

---

## 🤔 What is CollabNotes?

Think of CollabNotes like a **Google Doc for your notes**, but smarter. It's a place where you can write, organize, and work together with your team in real-time — with AI helping you along the way.

### Everyday Examples

**📝 For Students**
> You and your study group are preparing for exams. You create a note called "Biology Chapter 5" and share it with your friends. Everyone can add their own notes simultaneously — while you type your understanding of cell division, your friend adds diagrams, and another writes key points. At the end, the AI can summarize everything into bullet points for quick revision.

**💼 For Work Teams**
> Your project team needs to document meeting notes. Instead of one person typing while others wait, multiple team members can edit the same document live. The AI can instantly generate a summary, suggest relevant tags like "urgent", "action-items", or "follow-up", and even propose a catchy title like "Sprint 3 Planning — Key Decisions".

**🧠 For Personal Knowledge**
> You're learning a new skill like cooking or coding. You keep adding tips, recipes, or code snippets to your personal notes. The AI can help organize them by suggesting tags and even summarize your learning into a quick one-liner or poem.

### Why It's Different

| Traditional Notes | CollabNotes |
|-----------------|-------------|
| Write alone | Write together, live |
| Manual summarizing | AI summarises instantly |
| Organizing is hard | AI suggests tags & titles |
| Hard to find old notes | Searchable with smart suggestions |

In short: **It's like having a smart teammate who helps you write, organize, and summarize — all in real-time.**

---

## 📝 Description

**CollabNotes** is a real-time collaborative note-taking application with built-in AI capabilities. Write, organize, and collaborate on notes with your team while leveraging AI to summarize content, suggest titles, and extract tags automatically.

Built with a modern tech stack featuring **React**, **Node.js**, **Socket.io** for real-time sync, and **NVIDIA Llama 4 (NIM)** for AI-powered features.

---

## 🔗 Live Demo

🚀 **Access the app**: [https://realtime-notes-ai.vercel.app](https://realtime-notes-ai.vercel.app)

> **Note**: The backend is deployed on Railway. For the best experience, ensure the backend service is running.

---

## ✨ Features

### Core Features
- 📝 **Rich Text Note Editor** — Create and edit notes with a beautiful, distraction-free interface
- 🔄 **Real-time Collaboration** — Changes sync instantly across all connected clients via Socket.io
- 👥 **Collaborative Editing** — Share notes with teammates and see their cursor positions live
- 🏷️ **Tag System** — Organize notes with customizable tags
- 📚 **Version History** — Never lose your work with automatic version snapshots

### AI-Powered Features
- 🤖 **AI Summaries** — Generate bullet points, paragraphs, poems, or key takeaways from your notes
- 🎯 **Smart Auto-Title** — AI suggests concise titles based on your content
- 🏷️ **AI Tag Suggestions** — Get intelligent tag recommendations
- 📊 **Multiple Summary Styles** — Choose from:
  - Bullet Points
  - Paragraph
  - Poetic
  - One-Liner
  - Key Takeaways
  - ELI5 (Explain Like I'm 5)

### UI/UX Features
- 🌌 **Aurora Background** — Beautiful animated gradient background with drifting stars
- 📱 **Responsive Design** — Works seamlessly on desktop and mobile
- 🎨 **Modern Dark Theme** — Easy on the eyes with a sleek dark aesthetic
- 📦 **Archive & Delete** — Manage notes with smooth animations
- 💬 **Floating Action Menu** — Quick access to upcoming features

---

## 🛠 Tech Stack

### Frontend
| Technology | Purpose |
|------------|---------|
| **React 18** | UI Framework |
| **Vite** | Build Tool |
| **Tailwind CSS** | Styling |
| **Socket.io Client** | Real-time Communication |
| **React Router** | Navigation |
| **Axios** | HTTP Client |

### Backend
| Technology | Purpose |
|------------|---------|
| **Node.js** | Runtime |
| **Express** | Web Framework |
| **Socket.io** | Real-time Server |
| **MongoDB (Atlas)** | Database |
| **NVIDIA Llama 4 (NIM)** | AI Summarization |
| **Passport.js** | Google OAuth |
| **Helmet** | Security |

### Deployment
| Service | Purpose |
|---------|---------|
| **Vercel** | Frontend Hosting |
| **Railway** | Backend API |
| **MongoDB Atlas** | Database |

---

## 🏗 Architecture

```mermaid
flowchart LR
    subgraph Client["📱 Frontend - Vercel"]
        direction TB
        R[React 18 App]
        Rc[React Context]
        NE[Note Editor]
        AI[AI Summary]
        SOC[Socket.io Client]
        R --> Rc
        NE --> SOC
        NE --> AI
    end

    subgraph Server["⚙️ Backend - Railway"]
        direction TB
        E[Express Server]
        SOC_S[Socket.io Server]
        API[REST API Routes]
        AUTH[Passport + JWT]
        DB[(MongoDB Atlas)]
        AI_SRV[NVIDIA Llama 4]

        E --> SOC_S
        E --> API
        E --> AUTH
        E --> DB
        API --> AI_SRV
    end

    Client <-.HTTPS.-> Server
    SOC <--> SOC_S
```

### System Components

| Component | Technology | Purpose |
|-----------|------------|---------|
| Frontend | React 18 + Vite | User interface |
| Styling | Tailwind CSS | Dark theme UI |
| Real-time | Socket.io | Live sync & cursors |
| Auth | Passport + JWT | Google OAuth login |
| Database | MongoDB Atlas | Note storage |
| AI | NVIDIA Llama 4 | Summaries & suggestions |

### Data Flow

```mermaid
sequenceDiagram
    autonumber
    participant User
    participant React
    participant Socket
    participant Express
    participant Mongo
    participant Llama

    Note over User,React: Note Editing
    User->>React: Writes note
    React->>Socket: Emit note-update
    Socket->>Express: Broadcast to room
    Express->>Mongo: Save note
    Express-->>Socket: Emit to room
    Socket-->>React: Receive update
    React->>User: UI updates real-time

    Note over User,React: AI Summary
    User->>React: Click "Summarise"
    React->>Express: POST /api/summary/:noteId
    Express->>Llama: Send content + style
    Llama-->>Express: Generated summary
    Express-->>React: Return summary
    React->>User: Display AI summary
```

### Real-time Sync Flow

```mermaid
sequenceDiagram
    autonumber
    participant A as User A
    participant B as User B
    participant SOC as Socket Server
    participant DB as MongoDB

    Note over A,B: Note Create
    A->>SOC: Join note room
    B->>SOC: Join note room
    A->>SOC: note-update event
    SOC->>DB: Save note
    SOC-->>B: Broadcast to room
    B->>B: UI auto-updates
```

---

## 📸 Screenshots

> Add your screenshots here

| Login Page | Dashboard | Note Editor with AI |
|------------|-----------|---------------------|
| ![Login]() | ![Dashboard]() | ![Editor]() |

| Sidebar with Archive | AI Summary Panel | Mobile View |
|---------------------|------------------|-------------|
| ![Sidebar]() | ![AI Panel]() | ![Mobile]() |

---

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- npm or yarn
- MongoDB Atlas account (free tier)
- Google Cloud Console project (for OAuth)
- NVIDIA NIM API key (for AI features)

### Clone the Repository

```bash
git clone https://github.com/your-username/collab-notes.git
cd collab-notes
```

### Backend Setup

```bash
cd server
touch .env
```

Edit `.env` with your credentials:

```env
# Server
PORT=5000
NODE_ENV=development

# MongoDB
MONGO_URI=your_mongodb_connection_string

# JWT
JWT_SECRET=your_super_secret_random_string

# Google OAuth
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
CLIENT_URL=http://localhost:5173

# NVIDIA AI
NIM_API_KEY=your_nvidia_api_key
```

Update the Google OAuth callback in `server/config/passport.js` to match your local URL, for example:

```
http://localhost:5000/api/auth/google/callback
```

Install and run:

```bash
npm install
npm run dev
```

### Frontend Setup

```bash
cd client
touch .env
```

Edit `.env`:

```env
VITE_SERVER_URL=http://localhost:5000
```

Install and run:

```bash
npm install
npm run dev
```

---

## 📦 Environment Variables

### Server (.env)

| Variable | Description | Required |
|----------|-------------|----------|
| `PORT` | Server port | Yes |
| `MONGO_URI` | MongoDB connection string | Yes |
| `JWT_SECRET` | Secret for JWT tokens | Yes |
| `GOOGLE_CLIENT_ID` | Google OAuth Client ID | Yes |
| `GOOGLE_CLIENT_SECRET` | Google OAuth Client Secret | Yes |
| `CLIENT_URL` | Frontend URL | Yes |
| `NIM_API_KEY` | NVIDIA API key for Llama 4 | Yes |

### Client (.env)

| Variable | Description | Default |
|----------|-------------|---------|
| `VITE_SERVER_URL` | Backend URL | http://localhost:5000 |

---

## 🔧 API Endpoints

### Authentication
- `GET /api/auth/google` — Google OAuth login
- `GET /api/auth/google/callback` — OAuth callback
- `GET /api/auth/me` — Get current user
- `POST /api/auth/logout` — Logout user

### Notes
- `GET /api/notes` — List user's notes
- `POST /api/notes` — Create new note
- `GET /api/notes/:id` — Get single note
- `PUT /api/notes/:id` — Update note
- `DELETE /api/notes/:id` — Delete note (owner only)
- `POST /api/notes/:id/collaborators` — Add collaborator by email (owner only)
- `PATCH /api/notes/:id/archive` — Toggle archive
- `PATCH /api/notes/:id/restore` — Restore version

### AI Features
- `POST /api/summary/:noteId` — Generate AI summary
- `GET /api/summary/status` — AI service health check
- `POST /api/ai/suggest` — Get title & tag suggestions

---

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License.

---

## 🙏 Acknowledgments

- [NVIDIA Llama 4](https://build.nvidia.com/) — AI-powered summaries
- [MongoDB Atlas](https://www.mongodb.com/atlas) — Free database hosting
- [Vercel](https://vercel.com) — Free frontend hosting
- [Railway](https://railway.app) — Free backend hosting

---

<p align="center">Made with ❤️ using React, Node.js, and AI</p>
