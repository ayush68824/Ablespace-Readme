# Task Manager

A collaborative task management app where teams can create, assign, and track tasks in real-time. Built with Next.js and Express, using PostgreSQL for data storage and Socket.io for live updates.

## What it does

Users can register, log in, and start creating tasks right away. Each task has a title, description, due date, priority level (Low, Medium, High, Urgent), and status (To Do, In Progress, Review, Completed). You can assign tasks to other team members, and they'll get notified instantly when something is assigned to them.

The dashboard shows three views: tasks assigned to you, tasks you created, and overdue tasks. There's filtering by status and priority, plus sorting by due date. When someone updates a task, everyone sees the change immediately thanks to Socket.io.

All task changes are logged in an audit trail, so you can see who changed what and when. The UI updates optimistically, so status changes feel instant even before the server confirms.

## Tech stack

Frontend is Next.js 14 with TypeScript and Tailwind CSS. Using SWR for data fetching because it handles caching and revalidation automatically. Forms are managed with React Hook Form and validated with Zod. Socket.io client connects to the backend for real-time updates.

Backend is Express with TypeScript. Using Prisma as the ORM because it's type-safe and makes database work straightforward. Authentication is JWT-based, with tokens stored in HttpOnly cookies for security. All API inputs are validated with Zod schemas before hitting the database.

PostgreSQL was the obvious choice for relational data. The schema is simple: users, tasks, and audit logs. Tasks reference their creator and assignee, and audit logs track every change.

## Project structure

The codebase is split into frontend and backend folders. Frontend has the typical Next.js structure with pages, components, and lib utilities. Backend follows a service/repository pattern - controllers handle HTTP, services contain business logic, and repositories deal with database queries. This keeps things organized and makes testing easier.

## Getting started

You'll need Node.js 20+ and a PostgreSQL database. I'm using Supabase for the hosted database, but any Postgres instance works.

First, clone the repo and install dependencies for both frontend and backend:

```bash
cd backend && npm install
cd ../frontend && npm install
```

Set up the backend environment. Copy `.env.example` to `.env` in the backend folder and fill in your database URL. The connection string should look like:

```
DATABASE_URL="postgresql://user:password@host:5432/database?sslmode=require"
```

If you're using Supabase, make sure to use the pooled connection string (the one with `pooler.supabase.com`) and include `?sslmode=require` at the end.

Run the database migrations:

```bash
cd backend
npx prisma migrate dev
npx prisma generate
```

This creates all the tables. Start the backend server:

```bash
npm run dev
```

The API will be running on `http://localhost:5000`.

For the frontend, create a `.env.local` file in the frontend folder:

```
NEXT_PUBLIC_API_URL=http://localhost:5000
```

Then start the dev server:

```bash
cd frontend
npm run dev
```

Open `http://localhost:3000` and you should see the login page. Register a new account and start creating tasks.

## Docker setup

There's a `docker-compose.yml` at the root that spins up everything: PostgreSQL, backend, and frontend. Just run `docker-compose up` and it handles the rest. Useful for quick local testing without setting up Postgres manually.

## API endpoints

All API routes are under `/api/v1`. Authentication endpoints are `/api/v1/auth/*` - register, login, logout, get current user, update profile. Task endpoints are `/api/v1/tasks/*` - create, read, update, delete, plus special ones like `/tasks/assigned/me` and `/tasks/overdue/me`.

The task list endpoint accepts query parameters for filtering and sorting. For example, `GET /api/v1/tasks?status=InProgress&priority=High&sortBy=dueDate&sortOrder=asc` returns all high-priority in-progress tasks sorted by due date.

All task endpoints require authentication. The JWT token is sent via HttpOnly cookie, so you don't need to manually include it in requests.

## Real-time updates

Socket.io handles live updates. When a task is updated, the backend emits a `task:updated` event that all connected clients receive. When a task is assigned, the backend sends a `task:assigned` event specifically to the assigned user's socket room. The frontend listens for these events and updates the UI accordingly.

## Testing

There are unit tests for the auth service and task service in the backend. Run them with `npm test` in the backend folder. The tests cover registration, login, task creation, updates, and authorization checks.

## Deployment

I deployed the frontend to Netlify and the backend to Render. Both platforms connect to GitHub and auto-deploy on push.

For the backend on Render, set these environment variables:
- `DATABASE_URL` - your PostgreSQL connection string (use pooled connection for Supabase)
- `JWT_SECRET` - a long random string for signing tokens
- `JWT_EXPIRES_IN` - token expiration (default is 7d)
- `NODE_ENV` - set to `production`
- `FRONTEND_URL` - your Netlify frontend URL
- `PORT` - Render sets this automatically, but 5000 works for local

For the frontend on Netlify, set:
- `NEXT_PUBLIC_API_URL` - your Render backend URL (just the base URL, the code adds `/api/v1` automatically)

Important: make sure `NODE_ENV=production` is set on Render, otherwise cookies won't work correctly for cross-site requests. The backend sets `SameSite=None` and `Secure` flags only in production mode.

## Things to know

The user list endpoint returns all users, which is fine for small teams but you'd want pagination for larger organizations. Socket.io broadcasts to all connected clients - for massive scale you'd want Redis pub/sub, but for most use cases this works fine.

Audit logs are stored in the same database. If you're dealing with huge volumes, moving them to a separate logging service would make sense. But for now, having everything in one place keeps it simple.

The UI uses a dark theme with Tailwind. It's responsive and works on mobile, though the desktop experience is where it really shines.

## License

This was built as a coding assessment project.
