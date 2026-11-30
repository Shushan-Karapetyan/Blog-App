# Blog App

A full-stack blog application where people can publish and discover posts, interact through likes and comments, connect with other users, and chat in real time.

## Features

- Browse, search, and paginate blog posts; signed-in users can create, edit, and delete their posts.
- Add images to posts and comment on posts.
- Create an account, sign in, and manage friendships.
- Chat with other users in real time, including group chats.

## Tech stack

- **Frontend:** Next.js, React, TypeScript, Tailwind CSS, and Ant Design
- **Backend:** Node.js, Express, and TypeScript
- **Database:** PostgreSQL with Sequelize
- **Real-time messaging:** WebSockets

## Run locally

You will need Node.js with npm and a PostgreSQL database.

### 1. Configure the backend

Create `server/.env` with the following values:

```env
PORT=3003
DB_USERNAME=your_postgres_username
DB_PASSWORD=your_postgres_password
DB_NAME=blog_app
HOSTNAME=localhost
JWT_SECRET=replace_with_a_long_random_secret
```

Create the `blog_app` database in PostgreSQL

Create the database:

```sh
psql -U postgres -c "CREATE DATABASE blog_app;"
```

then install the backend dependencies and apply the database migrations:

```sh
cd server
npm install
npm run db:migrate
npm run dev
```

The API and WebSocket server run on port `3003`.

### 2. Start the frontend

In a second terminal, install the frontend dependencies and start Next.js:

```sh
cd client
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The frontend is configured to connect to the backend at `http://localhost:3003`.

## Project structure

```text
client/   Next.js frontend
server/   Express API, WebSocket server, database models, and migrations
```

The frontend API and WebSocket addresses, as well as the backend CORS origin, are currently configured for local development. Update those settings before deploying the application to other hosts.
