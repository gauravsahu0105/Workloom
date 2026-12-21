# Workloom

A collaborative task management platform designed to help teams
organize projects, assign responsibilities, track progress, and
meet deadlines.

## Features

- **Authentication** — User registration and login with JWT-based sessions.
- **Project Management** — Create projects and manage team members.
- **Task Management** — Assign tasks with descriptions, priorities, and deadlines.
- **Role-Based Access** — Separate permissions for admins and members.
- **Dashboard Analytics** — Track completed, ongoing, and overdue tasks.
- **Workload Insights** — Monitor task distribution across team members.

## Tech Stack

| Category | Technology |
|----------|------------|
| Framework | Next.js 14 (App Router) |
| Language | TypeScript |
| Frontend | React, Tailwind CSS |
| Backend | Next.js API Routes |
| Database | PostgreSQL |
| ORM | Prisma |
| Authentication | JWT, bcryptjs |
| Validation | Zod |
| Deployment | Railway |

## Getting Started

### Prerequisites

- Node.js and npm
- PostgreSQL
- Git

### 1. Clone the repository

```bash
git clone https://github.com/DAR3D3V1L/Workloom.git
cd Workloom
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the project root.

```env
DATABASE_URL="postgresql://username:password@localhost:5432/workloom"
JWT_SECRET="your-generated-secret"
```

Replace the database credentials with your own.

Generate a secure JWT secret using:

```bash
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
```

> The current Prisma schema requires PostgreSQL. Replace the
> SQLite connection string if copying from `.env.example`.

### 4. Initialize the database

```bash
npx prisma generate
npx prisma db push
```

### 5. Start the development server

```bash
npm run dev
```

Open [http://localhost:3000/dashboard](http://localhost:3000/dashboard)
to create an account and start using Workloom.

## User Roles

| Capability | Admin | Member |
|------------|:-----:|:------:|
| Create projects | ✅ | ❌ |
| Manage team members | ✅ | ❌ |
| Create and assign tasks | ✅ | ❌ |
| Manage task details | ✅ | ❌ |
| View assigned tasks | ✅ | ✅ |
| Update assigned task status | ✅ | ✅ |

An admin account automatically receives a default team project
upon registration.

## Task Workflow

Tasks progress through three statuses:

```mermaid
flowchart LR
    A[To Do] --> B[In Progress]
    B --> C[Done]
```

Each task supports three priority levels:

- 🟢 **Low**
- 🟡 **Medium**
- 🔴 **High**

## Dashboard Analytics

The dashboard provides an overview of project activity, including:

- Total tasks
- Tasks in progress
- Completed tasks
- Overdue tasks
- Tasks per team member

## Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm start` | Start the production server |
| `npm run lint` | Run ESLint |
| `npx prisma studio` | Open the database management interface |

## Deployment on Railway

1. Connect this repository to a Railway project.
2. Add a PostgreSQL service.
3. Configure the `DATABASE_URL` and `JWT_SECRET` environment variables.
4. Initialize the empty database using `npx prisma db push`.
5. Configure the build and start commands.

**Build command**

```bash
npx prisma generate && npm run build
```

**Start command**

```bash
npm run start -- -p $PORT
```


## Author

[**DAR3D3V1L**](https://dar3d3v1l.github.io/)
