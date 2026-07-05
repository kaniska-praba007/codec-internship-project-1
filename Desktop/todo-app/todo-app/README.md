# Todo App

A polished full-stack todo application with JWT authentication, user-owned task CRUD, status workflow, filtering, pagination, and a responsive React dashboard.

## Features

- Secure register/login flow with JWT auth
- Persistent sessions in `localStorage`
- Create, update, filter, and delete tasks per user
- Task status flow: Pending, In-Progress, Completed
- Pagination support for larger task lists
- Responsive UI with a clean dashboard layout

## Tech Stack

- Frontend: React, React Router, Axios
- Backend: Node.js, Express, MongoDB, Mongoose
- Auth: JWT, bcryptjs
- Validation and security: express-validator, helmet, cors

## Project Structure

- `client/` - React app
- `server/` - Express API

## Local Setup

### 1. Install dependencies

```bash
cd server
npm install

cd ../client
npm install
```

### 2. Configure environment variables

Create a `.env` file in the project root:

```env
MONGO_URI=mongodb://127.0.0.1:27017/todoapp
JWT_SECRET=replace_with_a_long_random_secret
PORT=5000
CLIENT_URL=http://localhost:3002
```

Notes:

- The `.env` file is ignored by Git and should never be committed.
- The app can fall back to in-memory MongoDB for quick local preview if a local MongoDB server is unavailable.

### 3. Run the app

Start the backend:

```bash
cd server
npm start
```

Start the frontend:

```bash
cd client
npm start
```

If port `3000` is already in use, Create React App may prompt to use another port. In this workspace it has been using `3002`.

## Demo Credentials

For local preview, you can use:

- Email: `demo.user@example.com`
- Password: `DemoUser123!`

## API Endpoints

### Auth

- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Log in a user
- `GET /api/auth/me` - Return the authenticated user

### Tasks

- `POST /api/tasks` - Create a task
- `GET /api/tasks` - Get the authenticated user's tasks
- `PATCH /api/tasks/:id` - Update a task
- `DELETE /api/tasks/:id` - Delete a task

## Current Status

- Setup: Repo initialized and database wiring in place
- Security: Auth working and JWT stored in `localStorage`
- Logic: Full CRUD plus task-user association
- Frontend: Responsive UI with filtering and dashboard flow
- Final: README updated for GitHub and local setup
