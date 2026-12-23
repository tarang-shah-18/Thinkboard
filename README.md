# ThinkBoard – MERN Stack Note Taking App

ThinkBoard is a full-stack note-taking application built with the MERN stack (**MongoDB**, **Express.js**, **React**, **Node.js**). It allows users to create, view, edit, and delete notes with a clean Vite + Tailwind CSS UI and sliding-window API rate limiting powered by **Upstash Redis**.

## Features

- **Create, view, and delete notes** with dedicated detail and creation pages (`HomePage.jsx`, `CreatePage.jsx`, `NoteDetailPage.jsx`)
- **Responsive UI** built with React, Vite, and Tailwind CSS
- **RESTful API** with Express.js and Mongoose (`notesRoutes.js`, `notesController.js`)
- **Sliding-Window Rate Limiting** (`backend/src/middleware/rateLimiter.js` & `upstash.js`: 10 requests per 20 s via `@upstash/ratelimit` and `@upstash/redis`, paired with `RateLimitedUi.jsx`)
- **Toast notifications & error handling** via `react-hot-toast` and `axios`

## Tech Stack

- **Frontend:** React, Vite, Tailwind CSS, React Router, Axios, Lucide Icons, React Hot Toast
- **Backend:** Node.js, Express.js, MongoDB, Mongoose, Upstash Redis (`@upstash/ratelimit`), CORS, dotenv

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/tarang-shah-18/Thinkboard.git
   cd Thinkboard
   ```

2. **Install dependencies:**
   ```bash
   cd backend && npm install
   cd ../frontend && npm install
   ```

3. **Set environment variables (`backend/.env`):**
   ```env
   MONGO_URI=your_mongodb_connection_string
   UPSTASH_REDIS_REST_URL=your_upstash_redis_url
   UPSTASH_REDIS_REST_TOKEN=your_upstash_redis_token
   PORT=5001
   NODE_ENV=development
   ```

4. **Run backend & frontend servers:**
   ```bash
   cd backend && npm run dev
   # in another terminal:
   cd frontend && npm run dev
   ```

## License

This project is licensed under the MIT License.