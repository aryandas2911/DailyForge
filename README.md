<div align="center">

# 🔨 DailyForge

### Build routines. Forge habits. Own your week.

**DailyForge** is an open-source fullstack MERN productivity app that lets you design, manage, and visualize your weekly routines — with drag-and-drop scheduling, a smart task library, and overlap protection built right in.

[![GSSoC](https://img.shields.io/badge/GSSoC-2026-orange?style=for-the-badge)](https://gssoc.girlscript.tech/)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen?style=for-the-badge)](CONTRIBUTING.md)
[![Stars](https://img.shields.io/github/stars/aryandas2911/DailyForge?style=for-the-badge)](https://github.com/aryandas2911/DailyForge/stargazers)

[🌐 Live Demo](#-live-demo) · [⚡ Quick Start](#-quick-start) · [🤝 Contribute](#-contribution-guidelines) · [📸 Screenshots](#-screenshots)

</div>

---

## 📑 Table of Contents

- [🚀 Project Overview](#-project-overview)
- [🌐 Live Demo](#-live-demo)
- [✨ Features](#-features)
- [🏗 Tech Stack](#-tech-stack)
- [📂 Project Structure](#-project-structure)
- [⚡ Quick Start](#-quick-start)
- [🔐 Environment Variables](#-environment-variables)
- [🌐 Google Authentication Setup](#-google-authentication-setup)
- [❓ FAQ](#-faq)
- [🛠 Troubleshooting](#-troubleshooting)
- [🤝 Contribution Guidelines](#-contribution-guidelines)
- [🏷 Issue Guidelines](#-issue-guidelines)
- [📸 Screenshots](#-screenshots)
- [📬 Getting Help](#-getting-help)
- [📬 Contact & Community](#-contact--community)

---

## 🚀 Project Overview

Most productivity tools are either too bloated or too simple. **DailyForge** is a no-nonsense weekly planner that gives you total control over your schedule — built by students, for students and professionals alike.

**What it does:**

- Build a reusable **task library** with custom durations, colors, and categories
- Design **weekly routines** by dragging tasks into a visual time grid
- Save, update, and delete **routines** with one click
- Automatically detects and prevents **scheduling conflicts** for the same day

**Why it matters:**  
Most people don't fail to plan — they fail to stick to a plan. DailyForge makes routines feel visual and deliberate, making habits easier to build and track.

**Key highlights:**

- ⚡ Drag-and-drop weekly planner powered by `@dnd-kit`
- 🔒 Secure JWT authentication with bcrypt password hashing
- 🗂️ Reusable routine templates to clone and reuse schedules
- 🚫 Conflict detection — no overlapping tasks on the same day
- 📱 Clean, responsive UI built with React 19 + Tailwind CSS v4

---

## 🌐 Live Demo

| Service        | URL                                                                                            |
| -------------- | ---------------------------------------------------------------------------------------------- |
| 🖥️ Frontend    | [https://dailyforge-frontend-lhjq.onrender.com](https://dailyforge-frontend-lhjq.onrender.com) |
| ⚙️ Backend API | [https://dailyforge-backend.onrender.com](https://dailyforge-backend.onrender.com)             |

> ⚠️ Deployed on Render's free tier — first load may take 30–60 seconds to spin up.

---

## ✨ Features

### 🔐 Authentication

- Signup / Login with JWT-based session management
- Protected routes — unauthenticated users are redirected to login
- Passwords hashed with bcrypt

### 📋 Task Management

- Create tasks with: title, duration, color, and category
- Edit and delete tasks from your personal task library
- Tasks persist across sessions

### 🗓️ Routine Builder

- Drag tasks from your library onto a **7-day weekly grid**
- Time-slot-based placement with visual feedback
- Overlap detection prevents conflicting task placement on the same day

### 📊 Dashboard

- **Interactive Contribution Heatmap**: A premium, GitHub-style 371-day productivity calendar that tracks consistency with stunning teal and glowing mint aesthetics.
  - **4-Level Visual Scale**: Cell intensities map to completed counts (1 task $\rightarrow$ low, 2 tasks $\rightarrow$ medium, 3+ tasks $\rightarrow$ perfect glowing mint).
  - **Streak & Productivity Tracking**: Real-time calculations of current streaks, longest streaks, total productive days, and average day-wise completion rate.
  - **Completing Date-Matching**: Tracks contributions using the actual task completion timestamp (`completedAt`), fully timezone-robust to your local browser.
  - **Micro-Animations & Smart Tooltips**: Staggered cell entry animations and edge-aware floating tooltips that slide horizontally to prevent bounding box clipping.
  - **Upcoming Days Protection**: Future dates automatically render as hidden, transparent slots until they arrive.
- View all saved routines at a glance
- Quick access to edit or delete any routine
- Summary stats for your weekly schedule and completion progress

### ♻️ Routine Templates

- Save any routine as a reusable template
- Re-apply templates to any week in seconds

---

## 🏗 Tech Stack

### Frontend

| Technology          | Purpose                                   |
| ------------------- | ----------------------------------------- |
| React 19            | UI framework                              |
| Vite                | Build tool & dev server                   |
| Tailwind CSS v4     | Utility-first styling                     |
| `@dnd-kit/core`     | Drag-and-drop interactions                |
| Axios               | HTTP client for API calls                 |
| React Router DOM v7 | Client-side routing                       |
| Lucide React        | Icon library                              |
| Context API         | Global auth state management              |
| Firebase Client     | Google Sign-In authentication integration |

### Backend

| Technology                  | Purpose                                      |
| --------------------------- | -------------------------------------------- |
| Node.js                     | Runtime environment                          |
| Express.js v5               | REST API framework                           |
| MongoDB Atlas               | Cloud database                               |
| Mongoose v9                 | ODM for MongoDB                              |
| JSON Web Token (JWT)        | Stateless authentication                     |
| Bcrypt                      | Password hashing                             |
| Firebase token verification | RS256 Google ID token signature verification |
| dotenv                      | Environment variable management              |
| Nodemon                     | Dev server with hot-reload                   |

---

## 📂 Project Structure

```
DailyForge/
│
├── backend/
│   ├── config/                 # DB connection config
│   ├── controllers/
│   │   ├── authController.js   # Signup, login logic
│   │   ├── routineController.js
│   │   └── taskController.js
│   ├── middlewares/
│   │   └── authMiddleware.js   # JWT verification
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── routineRoutes.js
│   │   └── taskRoutes.js
│   ├── src/
│   │   ├── models/             # Mongoose schemas
│   │   │   ├── User.model.js
│   │   │   ├── Task.model.js
│   │   │   └── Routine.model.js
│   │   └── server.js           # Express app entry point
│   ├── .env                    # ← You create this (see below)
│   └── package.json
│
└── frontend/
    ├── public/
    ├── src/
    │   ├── api/
    │   │   └── axiosConfig.js  # Axios base URL config
    │   ├── components/
    │   │   ├── Dashboard/
    │   │   ├── Routine/
    │   │   ├── Task/
    │   │   ├── Navbar.jsx
    │   │   └── ProtectedRoutes.jsx
    │   ├── context/
    │   │   └── AuthContext.jsx
    │   ├── hooks/
    │   │   └── useTasks.js
    │   ├── pages/
    │   │   ├── Dashboard.jsx
    │   │   ├── RoutineBuilder.jsx
    │   │   ├── Tasks.jsx
    │   │   ├── Login.jsx
    │   │   └── Signup.jsx
    │   ├── utils/
    │   ├── App.jsx
    │   └── main.jsx
    ├── index.html
    ├── vite.config.js
    └── package.json
```

---

🔄 Project Setup Flow

Understanding the application flow makes it much easier for new contributors to navigate the codebase, debug issues, and add new features. The diagram below illustrates how a request travels through the application.

📊 High-Level Architecture

flowchart LR
    A["👤 User"] --> B["⚛️ React Frontend"]
    B --> C["🌐 Axios API Requests"]
    C --> D["🚀 Express.js Backend"]
    D --> E["🧩 Controllers"]
    E --> F["📦 Mongoose Models"]
    F --> G["🍃 MongoDB Atlas"]
    G --> H["📤 JSON Response"]
    H --> I["🔄 React State Update"]
    I --> J["🖥️ Updated UI"]

---

⚙️ Request Lifecycle

Step| Description
👤 1. User Interaction| The user creates, edits, deletes, or schedules a task from the React frontend.
🌐 2. API Communication| Axios sends an HTTP request to the Express backend API.
🚀 3. Route Handling| Express routes forward the request to the appropriate controller.
🧩 4. Business Logic| Controllers validate input, apply business rules, and prepare database operations.
📦 5. Database Layer| Mongoose communicates with MongoDB Atlas to store or retrieve application data.
📤 6. Server Response| The backend returns a JSON response containing the requested or updated data.
🔄 7. UI Update| React updates the application state and refreshes the interface instantly.

---

📂 Developer Workflow

Fork Repository
        │
        ▼
Clone Repository
        │
        ▼
Install Dependencies
        │
        ▼
Configure Environment Variables
        │
        ▼
Start Backend Server
        │
        ▼
Start Frontend Server
        │
        ▼
Build • Test • Contribute 🚀

---

💡 Why This Diagram?

- 🚀 Helps first-time contributors understand the project architecture.
- 📖 Provides a clear overview of the frontend → backend → database workflow.
- 🛠️ Makes debugging and feature development easier.
- 🤝 Improves onboarding for GSSoC and open-source contributors.
- 📚 Serves as a quick reference for the application's request lifecycle.

## ⚡ Quick Start

**Prerequisites:** Node.js v18+, npm v9+, a free [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) account

### 1. Clone the repository

```bash
git clone https://github.com/aryandas2911/DailyForge.git
cd DailyForge
```

---

### 2. Set up the Backend

```bash
cd backend
npm install
```

**Create your `.env` file from the given template** (see the [Environment Variables](#-environment-variables) section below):

```bash
# macOS / Linux
cp .env.example .env

# Windows (Command Prompt)
copy .env.example .env

# Windows (PowerShell)
Copy-Item .env.example .env
```

Then fill in your values (see the next section for what each variable means).

> ⚠️ **Local dev note:** The backend CORS origin is already configured for both the deployed frontend (`https://dailyforge-frontend-lhjq.onrender.com`) and local development (`http://localhost:5173`) in `backend/src/server.js`. No changes are needed for local development.

**Start the backend dev server:**

```bash
npm run dev
```

> ✅ Server should start at `http://localhost:5000`

---

### 3. Set up the Frontend

Open a **new terminal**, then:

```bash
cd frontend
npm install
```

> 💡 **Local dev note:** To point the frontend to your local backend, copy `frontend/.env.example` to `frontend/.env` and ensure `VITE_API_URL` is set to `http://localhost:5000/api`.

**Start the frontend dev server:**

```bash
npm run dev
```

> ✅ App should open at `http://localhost:5173`

---

### ✅ You're ready!

Open `http://localhost:5173`, sign up for an account, and start building your routines.

---

## 🔐 Environment Variables

### Backend — `backend/.env`

Copy the provided template to get started. **Never commit the .env to git.**

```env
PORT=5000
MONGO_URI=your_mongodb_atlas_connection_string
JWT_SECRET=your_super_secret_key_here
#CLIENT_ORIGIN=your_deployed_frontend_url
```

| Variable        | Required | Description                                                                                                                                                                                                                    |
| --------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `PORT`          | ✅       | Port on which the Express server runs (default: `5000`)                                                                                                                                                                        |
| `MONGO_URI`     | ✅       | Full MongoDB Atlas connection string — get it from your Atlas cluster's "Connect" menu                                                                                                                                         |
| `JWT_SECRET`    | ✅       | Secret key for signing JWTs — use any long, random string (e.g., `openssl rand -hex 32`)                                                                                                                                       |
| `CLIENT_ORIGIN` | ⬜       | _(Optional)_ Allowed CORS origin for API requests. Set this to your production frontend URL (e.g., `https://dailyforge-frontend-lhjq.onrender.com`). If not set, it defaults to `http://localhost:5173` for local development. |

**How to get `MONGO_URI`:**

1. Log into [MongoDB Atlas](https://cloud.mongodb.com)
2. Create a free M0 cluster (if you haven't)
3. Click **Connect** → **Connect your application** → Copy the connection string
4. Replace `<password>` with your DB user's password

### Frontend — `frontend/.env`

Copy the provided `.env.example` to a new file named `.env`.

| Variable                            | Required | Description                                                                                   |
| ----------------------------------- | -------- | --------------------------------------------------------------------------------------------- |
| `VITE_API_URL`                      | ✅       | Base URL for frontend API requests, usually `http://localhost:5000/api` in local development. |
| `VITE_FIREBASE_API_KEY`             | ✅       | Firebase client API key used by Firebase SDK for authentication.                              |
| `VITE_FIREBASE_AUTH_DOMAIN`         | ✅       | Firebase Auth domain for your project (e.g. `your-project.firebaseapp.com`).                  |
| `VITE_FIREBASE_PROJECT_ID`          | ✅       | Firebase project identifier used by the frontend and backend.                                 |
| `VITE_FIREBASE_STORAGE_BUCKET`      | ✅       | Firebase storage bucket name for your project (even if storage is not used directly).         |
| `VITE_FIREBASE_MESSAGING_SENDER_ID` | ✅       | Firebase messaging sender ID required for client configuration.                               |
| `VITE_FIREBASE_APP_ID`              | ✅       | Firebase app ID for the registered web app.                                                   |

**Running locally?** Update `VITE_API_URL` in your local `.env` file to `http://localhost:5000/api/`.

> Note: For Firebase credential values, see the existing [Google Authentication Setup](#-google-authentication-setup) section below.

---

## 🌐 Google Authentication Setup

DailyForge supports Google Authentication via Firebase. Follow these steps to configure and enable Google Sign-In:

### 1. Firebase Console Setup

1. Go to the [Firebase Console](https://console.firebase.google.com/) and click **Add project** to create a new project.
2. Once the project is created, click the **Web icon (`</>`)** on the Project Overview page to register a new Web App.
3. Copy the `firebaseConfig` object containing the API key, app ID, etc.
4. Go to **Build** → **Authentication** in the left sidebar and click **Get Started**.
5. Under the **Sign-in method** tab, click **Add new provider** and select **Google**.
6. Enable the provider, configure your support email, and click **Save**.

### 2. Environment Variables Configuration

To enable the frontend and backend integration, copy the configuration values into your respective `.env` files:

#### Frontend — `frontend/.env`

Append your Firebase client configuration to your local `.env` file:

```env
# Firebase Client configuration
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_auth_domain
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_storage_bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
VITE_FIREBASE_APP_ID=your_app_id
```

#### Backend — `backend/.env`

Add your Firebase Project ID to secure RS256 token verification:

```env
# Firebase verification configuration
FIREBASE_PROJECT_ID=your_project_id
```

---

## 🧩 REST API Reference

**Base URL:** `/api`

**JWT Authorization header:**

```http
Authorization: Bearer <token>
```

### Authentication

| Method | Endpoint                   | Auth Required | Description                        |
| ------ | -------------------------- | ------------- | ---------------------------------- |
| POST   | `/api/auth/signup`         | No            | Register a new user                |
| POST   | `/api/auth/login`          | No            | Login with email and password      |
| POST   | `/api/auth/google-login`   | No            | Login using Google authentication  |
| GET    | `/api/auth/user`           | Yes           | Get the current authenticated user |
| PUT    | `/api/auth/update-profile` | Yes           | Update the current user's profile  |
| POST   | `/api/auth/logout`         | Yes           | Log out the current user           |

### Tasks

| Method | Endpoint         | Auth Required | Description                              |
| ------ | ---------------- | ------------- | ---------------------------------------- |
| POST   | `/api/tasks`     | Yes           | Create a new task                        |
| GET    | `/api/tasks`     | Yes           | Get all tasks for the authenticated user |
| PUT    | `/api/tasks/:id` | Yes           | Update a task by ID                      |
| DELETE | `/api/tasks/:id` | Yes           | Delete a task by ID                      |

### Routines

| Method | Endpoint            | Auth Required | Description                                 |
| ------ | ------------------- | ------------- | ------------------------------------------- |
| POST   | `/api/routines`     | Yes           | Create a new routine                        |
| GET    | `/api/routines`     | Yes           | Get all routines for the authenticated user |
| PUT    | `/api/routines/:id` | Yes           | Update a routine by ID                      |
| DELETE | `/api/routines/:id` | Yes           | Delete a routine by ID                      |

### Analytics

| Method | Endpoint         | Auth Required | Description                                         |
| ------ | ---------------- | ------------- | --------------------------------------------------- |
| GET    | `/api/analytics` | Yes           | Get analytics/statistics for the authenticated user |

---


## 🔄 System Flow Overview

This section shows how the frontend, API requests, backend, and database interact during common actions like creating a task or scheduling a routine.

### 1. User Action (Frontend)
- The user creates a task or drags it into the routine grid.
- The React UI handles this using components in `frontend/src/components/` (e.g. TaskCard, RoutineGrid).
- State is managed via Context API / hooks.

### 2. API Request
- The frontend sends an HTTP request (Axios/fetch) to the backend:
  - `POST /api/tasks` for new tasks
  - `POST /api/routines` for routine changes
- Requests include the necessary payload (task details, routine metadata, user ID).

### 3. Backend Processing
- An Express route receives the request in `backend/routes/`.
- The corresponding controller (e.g. `taskController.js`, `routineController.js`) validates and processes the data.
- Business logic (conflicts, schedule rules, etc.) is handled here before hitting the database.

### 4. Database Layer
- Mongoose models (e.g. `Task.js`, `Routine.js`, `User.js`) define the schema.
- MongoDB stores tasks, routines, and user data.
- On success, the database returns the updated/created documents to the backend.

### 5. Response to Frontend
- The backend returns a JSON response with the latest task/routine state.
- The React app updates UI state (Context/hooks), so the grid and lists stay in sync with the backend.

### 💡 Why this section exists
- Helps new contributors see the full end-to-end flow quickly.
- Makes it easier to debug issues (know where to look: component → API → controller → model).
- Improves onboarding for new contributors (e.g. GSSoC participants).



---


## ❓ FAQ

### Why is the app slow on first load?

The project is deployed on Render’s free tier. Services may go to sleep after inactivity, so the first request can take around 30–60 seconds to respond.

Requests from the frontend time out after 15 seconds by default (`VITE_API_TIMEOUT` in `frontend/src/api/axios.js`), so a cold start can surface as a timeout — just retry; the next request goes through once the service is awake. To allow longer waits, set `VITE_API_TIMEOUT=60000` in `frontend/.env` and restart the dev server.

---

### Which Node.js version should I use?

Recommended versions:

- Node.js `v18+`
- npm `v9+`

Check your installed versions:

```bash
node -v
npm -v
```

---

### Do I need MongoDB installed locally?

No. DailyForge uses MongoDB Atlas, so you only need a free Atlas account and a valid connection string.

---

### Why am I getting CORS errors during local development?

Make sure:

- Your backend is running on `http://localhost:5000`. The server already allows `http://localhost:5173` and `http://127.0.0.1:5173` by default — **no code changes needed**.
- Your frontend `.env` contains:

```env
VITE_API_URL=http://localhost:5000/api
```

- If your frontend runs on a different origin (another port, a deployed preview URL), add it to `backend/.env` and restart the server:

```env
# Comma-separated list of extra allowed origins (backend/src/server.js)
CORS_ORIGIN=https://your-preview-url.example.com
```

`FRONTEND_URL` and `CLIENT_ORIGIN` in `backend/.env` are also accepted as allowed origins.

---

### Where should I add environment variables?

Backend variables go inside:

```bash
/backend/.env
```

Frontend variables go inside:

```bash
/frontend/.env
```

---

### Why does the backend exit immediately when I run `npm run dev`?

The backend fails fast when required configuration is missing — check the terminal output for the exact message:

- `FATAL ERROR: Missing required environment variable: <NAME>` — the server requires `PORT`, `MONGO_URI`, `JWT_SECRET`, and `FRONTEND_URL` (`backend/utils/envValidator.js`). Copy the template and fill in your values:

  ```bash
  cd backend
  cp .env.example .env
  ```

- `[FATAL] JWT_SECRET must be at least 32 characters for security` — generate a fresh secret and put it in `backend/.env`:

  ```bash
  openssl rand -hex 32
  ```

- `TWO_FACTOR_ENCRYPTION_KEY must be a 32-byte hex key` — the auth controller validates this key at startup (`backend/controllers/authController.js`). Generate one with:

  ```bash
  node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
  ```

After changing `backend/.env`, restart the server — environment variables are only read at startup.

---

### Why do I get "Session expired, please log in again"?

Your JWT has expired. Tokens are valid for `JWT_EXPIRES_IN` (24 hours by default, `7d` in `backend/.env.example`). Just log in again — there is nothing to fix in your setup. If it happens right after logging in, make sure the backend and the machine running it agree on the clock, and that you did not change `JWT_SECRET` after the token was issued (changing the secret invalidates every existing session).

---

### Why do I get "Too many authentication attempts, please try again later"?

Auth routes (`/api/auth`) are rate-limited to 20 requests per IP every 15 minutes (`backend/src/server.js`). Wait for the window to pass and try again. During development, repeated failed logins (for example from a script or a hot-reloading form) can trip this quickly.

---

### Why won't my routine save — "Tasks overlap on <day>"?

DailyForge blocks overlapping tasks on the same day by design. The error names the day (e.g. `Tasks overlap on Monday`). Shorten a task's duration or move one of the overlapping tasks to a different time slot, then save again. Copying a routine can hit the same check with `Copied tasks overlap on <day>`.

---

### Why is Google Sign-In failing?

Google Sign-In uses Firebase — see the [Google Authentication Setup](#-google-authentication-setup) section for the full setup. The usual causes:

- A `VITE_FIREBASE_*` variable is missing or wrong in `frontend/.env` — copy all six values from your Firebase project's web-app config.
- The Google provider is not enabled in the Firebase console (**Build → Authentication → Sign-in method → Google**).
- `FIREBASE_PROJECT_ID` is missing in `backend/.env` — the backend refuses unverified Firebase ID tokens without it. (`FIREBASE_AUTH_ALLOW_UNVERIFIED=true` exists for local development only; never enable it in production.)
- Your app's domain is not an authorized domain in the Firebase console (**Authentication → Settings → Authorized domains**).

---

### Can I use a local MongoDB instead of Atlas?

Yes. Either run MongoDB locally and point the backend at it:

```env
# backend/.env
MONGO_URI=mongodb://localhost:27017/dailyforge
```

or run the whole stack with Docker Compose, which starts a `mongo:7` container for you:

```bash
docker compose up --build
```

Inside Compose the backend connects to `mongodb://mongo:27017/dailyforge` (see `docker-compose.yml`); the frontend is served on `http://localhost:5173` and the backend on `http://localhost:5000`.

---

### Do I need Cloudinary or email credentials to run the app locally?

No. The server starts without them. Cloudinary (`CLOUD_API_NAME`, `CLOUD_API_KEY`, `CLOUD_API_SECRET`) is only used for profile-picture uploads, and the email settings (`EMAIL_SERVICE`, `EMAIL_FROM`, `EMAIL_PASS`) are only used for password-reset emails. Leave them unset for local development and add them only when you need those features.

---

## 🛠 Troubleshooting

| Issue                                  | Common Cause                                                     | Quick Fix                                                                                                                     |
| :------------------------------------- | :--------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------- |
| **CORS Errors**                        | Frontend origin is not in the backend's allowed list.            | `http://localhost:5173` is allowed by default. For any other origin, set `CORS_ORIGIN` (comma-separated) or `FRONTEND_URL` in `backend/.env` and restart the server. |
| **MongoDB Connection Error**           | Incorrect `MONGO_URI`, wrong credentials, or IP not whitelisted. | Verify `MONGO_URI`, replace `<password>` with correct DB password, and whitelist `0.0.0.0/0` in MongoDB Atlas Network Access. The backend logs `Error connecting to MongoDB: ...` and exits if it cannot connect. |
| **Backend Exits on Startup**           | Missing required env vars, short `JWT_SECRET`, or bad 2FA key.   | See the "Why does the backend exit immediately" FAQ above: copy `backend/.env.example` to `backend/.env`, use a 32+ character `JWT_SECRET`, and set a 64-character hex `TWO_FACTOR_ENCRYPTION_KEY`. |
| **Frontend Cannot Connect to Backend** | Backend not running, wrong API URL, or port mismatch.            | Set `VITE_API_URL=http://localhost:5000/api` and ensure backend is running on `http://localhost:5000`.                        |
| **JWT Authentication Errors**          | Missing or incorrect `JWT_SECRET`.                               | Add `JWT_SECRET` in `backend/.env` and restart the backend server.                                                            |
| **Session Expired / Invalid Token**    | Token older than `JWT_EXPIRES_IN` (24h by default), or `JWT_SECRET` changed. | Log in again to get a fresh token. If every request fails right after login, check that the backend's `JWT_SECRET` was not changed after the token was issued. |
| **Too Many Authentication Attempts**   | Auth rate limit: 20 requests per IP per 15 minutes.              | Wait for the window to pass and try again.                                                                                    |
| **Google Sign-In Fails**               | Firebase config missing, Google provider disabled, or no `FIREBASE_PROJECT_ID` on the backend. | Follow the [Google Authentication Setup](#-google-authentication-setup) section; set all six `VITE_FIREBASE_*` vars, enable the Google provider, and set `FIREBASE_PROJECT_ID` in `backend/.env`. |
| **Routine Won't Save ("Tasks overlap")** | Two tasks on the same day overlap in time.                     | Shorten a duration or move a task to another time slot, then save again.                                                      |
| **Requests Time Out on First Load**    | Render free tier cold start (30–60s) vs the 15s default request timeout. | Retry — the next request succeeds once the service is awake — or set `VITE_API_TIMEOUT=60000` in `frontend/.env`. |
| **Docker: Backend Can't Reach Mongo**  | `MONGO_URI` points at `localhost` instead of the Compose service name. | Inside Compose the database host is `mongo`: use `MONGO_URI=mongodb://mongo:27017/dailyforge` (already set in `docker-compose.yml`). |
| **Dependency Conflicts**               | React 19 / Tailwind v4 strict peer dependency issues.            | Run `npm install --legacy-peer-deps` in both frontend and backend directories.                                                |
| **Glitchy Drag-and-Drop**              | Browser extensions interfering with DOM events.                  | Test the app in **Incognito mode** or disable extensions.                                                                     |
| **Port Already in Use**                | Another process is using the same port.                          | Stop the running process or change `PORT` in `.env` (e.g., `PORT=5001`).                                                      |
| **Dependency Installation Issues**     | Corrupted `node_modules` or lock file conflicts.                 | Run `rm -rf node_modules package-lock.json && npm install`.                                                                   |

### Still stuck?

1. Reproduce the issue, then copy the full error from the backend terminal and the browser console (F12 → Console).
2. Search [existing issues](https://github.com/aryandas2911/DailyForge/issues) — someone may have hit the same error.
3. If nothing matches, [open a new issue](https://github.com/aryandas2911/DailyForge/issues/new) with the error output, the steps to reproduce, and your Node/npm versions (`node -v`, `npm -v`). See also [Getting Help](#-getting-help) and the [contribution guidelines](CONTRIBUTING.md).

---

## 🤝 Contribution Guidelines

We love contributions! DailyForge is actively participating in **GSSoC 2026** and welcomes contributors of all experience levels.

📄 **Read the full guidelines:** [CONTRIBUTING.md](CONTRIBUTING.md)

### Quick Contribution Flow

**1. Pick an issue**

- Browse [open issues](https://github.com/aryandas2911/DailyForge/issues)
- Look for `good first issue` if you're new
- Comment on the issue to get it assigned before starting work

**2. Fork & branch**

```bash
git clone https://github.com/<your-username>/DailyForge.git
cd DailyForge
git checkout -b <type>/<short-description>
```

**Branch naming convention:**

| Type          | Example                      |
| ------------- | ---------------------------- |
| New feature   | `feature/add-dark-mode`      |
| Bug fix       | `fix/login-redirect-loop`    |
| Documentation | `docs/update-readme`         |
| Refactor      | `refactor/task-hook-cleanup` |

**3. Make your changes**

- Keep changes focused — one issue per PR
- Follow the existing code style
- Test your changes locally before pushing

**4. Open a Pull Request**

- Fill out the PR template completely
- Link the issue it resolves using `Closes #<issue-number>`
- Request a review from a maintainer

> ⚠️ PRs without a linked issue or description will not be reviewed.

---

## 🏷 Issue Guidelines

We use labels to organize work. Here's what they mean:

| Label              | Meaning                                                        |
| ------------------ | -------------------------------------------------------------- |
| `good first issue` | Small, well-scoped tasks — perfect for first-time contributors |
| `bug`              | Something is broken or behaving incorrectly                    |
| `feature`          | New functionality to be added                                  |
| `documentation`    | Improvements to README, guides, or inline comments             |
| `help wanted`      | Maintainers need external input or assistance                  |
| `testing`          | Adding or improving test coverage                              |

**Tips for new contributors:**

- Start with `good first issue` — they're designed to be approachable
- Don't hesitate to ask questions in the issue comments
- One issue at a time — don't take on multiple issues until your first PR is merged

---

## 📸 Screenshots

### 🔐 Signup Page

![Signup Page](Screenshots/Signup.png)

### 📊 Dashboard Overview

![Dashboard](Screenshots/Dashboard.png)

### 📋 Tasks Page

![Tasks Page](Screenshots/Tasks.png)

### 🗓️ Drag-and-Drop Routine Builder

![Routine Builder](Screenshots/Routine.png)

---
---

# 🔄 Project Setup Flow Diagram

```mermaid
graph TD
    A[User Opens App] --> B[React Frontend]
    B --> C[API Request]
    C --> D[Express Server]
    D --> E[Controllers]
    E --> F[MongoDB Database]
    F --> G[JSON Response]
    G --> H[React State Update]
    H --> I[UI Re-render]
```

---

# 🏗️ System Architecture

| Layer | Technology | Responsibility |
|------|-----------|---------------|
| Frontend | React + Vite | User Interface |
| Backend | Express.js | API Services |
| Database | MongoDB | Data Storage |
| Authentication | Firebase | User Login |
| State Management | Context API | UI State |

---

# 📂 Project Structure

```text
frontend/
├── src/
│   ├── components/
│   ├── pages/
│   ├── hooks/
│   └── context/

backend/
├── controllers/
├── routes/
├── models/
└── middleware/
```

---

# ⚡ Request Lifecycle

1. User performs an action.
2. React captures the event.
3. API request is sent.
4. Express routes receive the request.
5. Controller processes logic.
6. Database is queried.
7. Response is returned.
8. React updates the interface.

---

# 🚀 Contribution Workflow

```mermaid
graph LR
    A[Fork Repository]
    B[Create Branch]
    C[Make Changes]
    D[Commit Changes]
    E[Push Branch]
    F[Open Pull Request]

    A --> B --> C --> D --> E --> F
```

---

# 🛠 Development Workflow

```bash
git clone repository
npm install
npm run dev
```

---

# 💡 Why This Section Matters

- Helps new contributors understand the codebase.
- Makes onboarding easier.
- Improves debugging.
- Explains frontend and backend interaction.
- Reduces confusion for first-time contributors.
- Improves GSSoC contributor experience.

---

## 📬 Getting Help

Need help with setup or contributing?

### You can:

- Open a GitHub Issue
- Comment on an existing issue for clarification
- Contact the maintainer through the email provided below

### Before asking for help:

- Read the setup instructions carefully
- Check the FAQ and Troubleshooting sections
- Search existing GitHub issues first

We welcome contributors of all experience levels 🚀

---

## 📬 Contact & Community

### 💖 Contributors

Thanks to all the amazing people who contribute to **DailyForge** 🚀

<p align="center">
  <a href="https://github.com/aryandas2911/DailyForge/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=aryandas2911/DailyForge" alt="Contributors"/>
  </a>
</p>

<br>

### ⭐ Project Support

<p align="center">
  <a href="https://github.com/aryandas2911/DailyForge/stargazers">
    <img src="https://img.shields.io/github/stars/aryandas2911/DailyForge?style=social" alt="Stars">
  </a>
  &nbsp;&nbsp;
  <a href="https://github.com/aryandas2911/DailyForge/network/members">
    <img src="https://img.shields.io/github/forks/aryandas2911/DailyForge?style=social" alt="Forks">
  </a>
</p>

<br>

Have questions, ideas, or want to connect with other contributors?

| Channel   | Link                                                               |
| --------- | ------------------------------------------------------------------ |
| 📧 Email  | aryandas2911@gmail.com                                             |
| 🐛 Issues | [GitHub Issues](https://github.com/aryandas2911/DailyForge/issues) |

---

<div align="center">

**Built with ❤️ for GSSoC 2026**

If DailyForge helped you, consider giving it a ⭐ — it helps more contributors find the project!

</div>
