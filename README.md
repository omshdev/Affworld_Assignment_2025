# Affworld Assignment 2025: Authentication, Task Management and Feed

A full-stack TypeScript web app where users can register and log in (email/password or Google), manage tasks on a drag-and-drop board, and share photo posts in a feed.

**Author:** Om Sharma ([GitHub](https://github.com/omshdev) · [X](https://x.com/OmSharma42306) · omsharma.83173@gmail.com)

This README was written with [Devin](https://devin.ai), the AI software engineer by Cognition, for Om Sharma.

## Features

### User Authentication
- **Register** with name, email and password (hashed with bcrypt).
- **Login** with email and password; the API returns a JWT.
- **Forgot password**: an OTP is emailed via Nodemailer, verified, then the password is reset.
- **Google login** via Firebase Authentication, verified on the backend with Firebase Admin.

### Task Management
- Create tasks with a name and description.
- Three columns: **Pending**, **Completed**, **Done**.
- Drag tasks between columns (`react-dnd`); the new status is saved automatically.
- Delete tasks, with a confirmation prompt.
- Tasks are scoped to the logged-in user.

### Feed
- Create posts with a photo and caption.
- Photos are uploaded to Cloudinary (via Multer).
- View all posts in a shared feed.

## Tech Stack

| Layer | Technologies |
|-------|--------------|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, MUI, React Router, react-dnd, Axios, Firebase |
| Backend | Node.js, Express, TypeScript, Mongoose, Zod, JWT, bcryptjs, Multer, Nodemailer, Firebase Admin |
| Database | MongoDB |
| Image hosting | Cloudinary |

## Project Structure

```
.
├── backend/            # Express + TypeScript API
│   └── src/
│       ├── api/        # Root router (/api/v1)
│       ├── routes/     # user, tasks, feed routes
│       ├── models/     # Mongoose models
│       ├── middlewares/# JWT / Google auth middleware
│       ├── services/   # Email service
│       ├── configs/    # Firebase Admin config
│       └── zodValidation/
└── frontend/           # React + Vite app
    └── src/
        ├── pages/      # Login, Register, Tasks, Feed, ...
        └── components/ # Task board, forms, OTP, ...
```

## API Endpoints

All routes are prefixed with `/api/v1`. Task and feed routes require an `Authorization` header (JWT or Firebase token).

| Method | Route | Description |
|--------|-------|-------------|
| POST | `/user/signup` | Register |
| POST | `/user/login` | Log in |
| POST | `/user/forgot-password` | Send OTP to email |
| POST | `/user/verify-otp` | Verify OTP |
| POST | `/user/reset-password` | Set a new password |
| POST | `/user/api/auth/google` | Google login |
| GET | `/task/tasks` | List the user's tasks |
| POST | `/task/tasks` | Create a task |
| PUT | `/task/tasks/:id` | Update a task (e.g. status) |
| DELETE | `/task/tasks/:id` | Delete a task |
| POST | `/posts/createPost` | Create a post (multipart, field `photo`) |
| GET | `/posts/getAllPost` | List all posts |

## Getting Started

### Prerequisites
- Node.js 18+
- MongoDB (local or Atlas)
- Cloudinary account
- Firebase project (for Google login)
- SMTP/email credentials (for password reset)

### 1. Clone and install

```bash
git clone https://github.com/omshdev/Affworld_Assignment_2025.git
cd Affworld_Assignment_2025
cd backend && npm install
cd ../frontend && npm install
```

### 2. Configure environment variables

Copy `demo_env.txt` to `.env` in both `backend/` and `frontend/`, then fill in the values.

**backend/.env**
```env
MONGODB_URI=
JWT_SECRET=

# Cloudinary
cloud_name=
api_key=
api_secret=

# Email service for forgot password (Nodemailer)
service=
user=
pass=

# Firebase Admin (Google login)
project_id=
private_key=
client_email=
```

**frontend/.env**
```env
VITE_API_URL=http://localhost:3000/api/v1/task
VITE_POSTS_URL=http://localhost:3000/api/v1/posts
VITE_BACKEND_URL=http://localhost:3000/api/v1
VITE_GOOGLE_LOGIN_URL=http://localhost:3000/api/v1/user/api/auth/google

VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
VITE_FIREBASE_MEASUREMENT_ID=
```

### 3. Run the backend (port 3000)

```bash
cd backend
npx tsc        # compiles src/ to dist/
node dist/index.js
```

### 4. Run the frontend (port 5173)

```bash
cd frontend
npm run dev
```

Open http://localhost:5173.

## Contact

Om Sharma: omsharma.83173@gmail.com · [X @OmSharma42306](https://x.com/OmSharma42306)
