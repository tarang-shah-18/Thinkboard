# ThinkBoard – MERN Stack Note Taking App

ThinkBoard is a full-stack note-taking application built with the MERN stack (MongoDB, Express.js, React, Node.js). It allows users to create, view, and delete notes with a clean, modern UI and includes rate limiting to prevent abuse.

## Features

- **Create, view, and delete notes**
- **Responsive UI** built with React and Tailwind CSS
- **RESTful API** with Express.js and MongoDB
- **Rate limiting** to prevent spam/abuse
- **Toast notifications** for user feedback
- **Error handling** for API and UI
- **Modern code structure** with reusable components

## Tech Stack

- **Frontend:** React, Tailwind CSS, React Router, Axios, Lucide Icons, React Hot Toast
- **Backend:** Node.js, Express.js, MongoDB, Mongoose, dotenv
- **Other:** Nodemon (dev), CORS, Rate Limiter

## Getting Started

### Prerequisites

- Node.js & npm
- MongoDB (local or Atlas)
- Git

### Installation

1. **Clone the repository:**
    ```
    git clone https://github.com/yourusername/thinkboard.git
    cd thinkboard
    ```

2. **Install backend dependencies:**
    ```
    cd backend
    npm install
    ```

3. **Install frontend dependencies:**
    ```
    cd ../frontend
    npm install
    ```

4. **Set up environment variables:**

    Create a `.env` file in the `backend` folder:
    ```
    MONGO_URI=your_mongodb_connection_string
    PORT=5001
    NODE_ENV=development
    ```

5. **Run the backend server:**
    ```
    cd ../backend
    npm run dev
    ```

6. **Run the frontend app:**
    ```
    cd ../frontend
    npm run dev
    ```

7. **Open your browser:**  
   Visit [https://thinkboard-helq.onrender.com]

## Project Structure

```
mern-stack-thinkboard/
│
├── backend/
│   ├── src/
│   │   ├── controllers/
│   │   ├── routes/
│   │   ├── models/
│   │   ├── middleware/
│   │   ├── config/
│   │   └── server.js
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── lib/
│   │   └── main.jsx
│   └── package.json
│
└── README.md
```

## License

This project is licensed under the MIT License.

---

**Happy Note Taking!!**
