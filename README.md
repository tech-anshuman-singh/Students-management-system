# Student Management System

A full-stack student directory for adding, browsing, searching, and deleting student records. The frontend is built with React and Vite, and the Express API stores records in MongoDB.

## Features

- Add students with a name, email address, and course
- View the student directory and total student count
- Search students by name, email, or course
- Delete student records
- Persist student data in MongoDB

## Tech Stack

- React 19 and Vite
- Node.js and Express 5
- MongoDB and Mongoose

## Requirements

- Node.js and npm
- A running MongoDB instance or MongoDB Atlas connection string

## Setup

### 1. Configure the backend

From the project root, install the backend dependencies:

```sh
cd backend
npm install
```

Create a `backend/.env` file with your MongoDB connection string:

```env
MONGO_URI=mongodb://127.0.0.1:27017/student_management
PORT=5000
```

Use your Atlas connection string for `MONGO_URI` if you are connecting to MongoDB Atlas. `PORT` is optional; the server defaults to port `5000`.
The backend uses Google Public DNS for Node.js DNS lookups; this does not change DNS settings for other Windows apps.

Start the API:

```sh
npm start
```

Check backend and database health at `http://localhost:5000/health`. It returns
HTTP 200 when MongoDB is connected and HTTP 503 when the database is unavailable.

### 2. Start the frontend

In a second terminal, from the project root:

```sh
cd frontend
npm install
npm run dev
```

Open the local URL printed by Vite, usually [http://localhost:5173](http://localhost:5173). For local development, set `VITE_API_URL=http://localhost:5000` in `frontend/.env.local`; otherwise the frontend uses same-origin `/api` routes.

## Deploy

The frontend can be deployed to Vercel from the repository root (the directory
containing `vercel.json`), not from `backend`. Vercel installs the frontend
dependencies and builds `frontend/dist` using the repository configuration. Set
`VITE_API_URL` in the Vercel project settings to the origin of your separately
deployed backend, for example:

```text
VITE_API_URL=https://your-backend.example.com
```

Deploy the `backend` directory separately as a Node.js service and configure
`MONGO_URI` there. The backend host must be able to reach MongoDB Atlas. Redeploy
the frontend after changing `VITE_API_URL`.

## API

The backend exposes these endpoints:

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/students` | Return all students |
| `POST` | `/students` | Add a student using `name`, `email`, and `course` |
| `DELETE` | `/students/:id` | Delete a student by MongoDB ID |

## Project Structure

```text
backend/
  index.js         Express API and MongoDB connection
  package.json
frontend/
  src/             React application
  package.json
  vite.config.js
```
