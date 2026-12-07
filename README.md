<div align="center">

# ProjectHub

**A full-stack project management and issue tracking app for small teams: Kanban boards, dashboards, team invitations, comments, notifications, attachments and Jira import.**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)
![Mantine](https://img.shields.io/badge/Mantine-339AF0?logo=mantine&logoColor=white)

</div>

![Overview dashboard](docs/screenshots/overview-dashboard.png)

---

## Table of contents

- [Features](#features)
- [Screenshots](#screenshots)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [Environment variables](#environment-variables)
- [Running tests](#running-tests)
- [Roles and permissions](#roles-and-permissions)
- [Acknowledgements](#acknowledgements)

## Features

### Boards and issues
- **Kanban board** with drag and drop for issues within and between columns
- **Custom columns:** create, rename, reorder by drag and drop, and delete safely (issues are moved, never lost)
- **Board and list views** for every project
- Issues of type **Task, Story or Bug** with priority, assignee, reporter and **due dates**
- Filter by title or assignee, plus **global issue search** (`Ctrl + K`)

### Dashboards
- **Overview dashboard:** project count, open, completed and overdue issues, and your assigned work
- **Per-project dashboard:** issue status and issue type charts, progress bar, and your assigned issues
- Activity chart for issues created and completed in the last 7 days
- **Sortable tables** everywhere: title, status (in board order), priority, due date, created date, assignee

### Collaboration
- **Comments** on issues, with edit and delete permissions
- **Notifications:** bell with unread count, dropdown, and a full history page for assignments, status changes and comments
- **Attachments:** upload, download and remove files on an issue, with a type allowlist, size limit and server-side validation, all behind a storage-provider abstraction (local disk by default)

### Teams and accounts
- **Team invitations:** admins invite people by name, email and role, optionally straight into projects
- Single-use, expiring invite links; statuses **Pending / Expired / Accepted / Revoked**, with resend and revoke
- Add people who already have an account with **Add existing account**
- **Roles:** Admin, Project Manager and Member
- Register, sign in, edit profile, and a **Quick Demo** mode that needs no account

### Security
- JWT authentication (Passport) with bcrypt-hashed passwords
- **Login rate limiting** per IP and per account
- Secure, email-based **password reset** with expiring single-use tokens
- Helmet, CORS allowlist and Zod request validation

### Import and export
- **Export** a project's issues as **CSV or JSON**
- **Import from Jira:** upload a Jira CSV export, map fields and statuses, preview, validate, then import

## Screenshots

| Sign in | Overview dashboard |
| :---: | :---: |
| ![Sign in](docs/screenshots/login.png) | ![Overview dashboard](docs/screenshots/overview-dashboard.png) |
| **Kanban board** | **Issue details, comments and attachments** |
| ![Kanban board](docs/screenshots/kanban-board.png) | ![Issue details](docs/screenshots/issue-details.png) |
| **Project dashboard** | **Admin settings and team invitations** |
| ![Project dashboard](docs/screenshots/project-dashboard.png) | ![Admin settings](docs/screenshots/admin-settings.png) |
| **Jira import** | **Project management** |
| ![Jira import](docs/screenshots/jira-import.png) | ![Project management](docs/screenshots/project-management.png) |
| **Notifications** | |
| ![Notifications](docs/screenshots/notifications.png) | |

## Tech stack

| Layer | Technologies |
| --- | --- |
| **Client** | React 18, TypeScript, React Query, Mantine UI, React Router, react-beautiful-dnd, Chart.js, Zod, Axios |
| **Server** | Node.js, Express, TypeScript, MongoDB with Mongoose, Passport JWT, bcrypt, Multer, Nodemailer, Helmet |
| **Testing** | React Testing Library and Jest (client); Node test runner with unit and API integration tests against a temporary MongoDB (server) |

## Project structure

```
project-hub/
├── client/                 # React + TypeScript frontend
│   └── src/
│       ├── api/            # API hooks per resource (issues, projects, comments, ...)
│       ├── components/     # Shared UI components
│       ├── features/       # Feature modules (kanban-board, dashboards, admin-settings,
│       │                   #   jira-import, notifications, auth, user, ...)
│       ├── hooks/          # Shared React hooks
│       ├── routes/         # App routing
│       └── utils/          # Helpers
├── server/                 # Express + TypeScript API
│   └── src/
│       ├── controllers/    # Route handlers
│       ├── models/         # Mongoose models (users, projects, issues, comments,
│       │                   #   notifications, attachments, invitations, ...)
│       ├── routes/         # REST endpoints
│       ├── middleware/     # Auth, role checks, validation, error handling
│       ├── services/       # Email providers (dev outbox, SMTP)
│       ├── storage/        # File storage providers for attachments
│       └── tests/          # Unit and integration tests
└── docs/screenshots/       # README images
```

## Getting started

### Prerequisites
- **Node.js** 18 or newer and npm
- **MongoDB**: a local instance or a MongoDB Atlas connection string

### 1. Clone the repository

```bash
git clone https://github.com/dhruvdev-799/project-hub.git
cd project-hub
```

### 2. Set up the server

```bash
cd server
cp .env.example .env      # then fill in your values
npm install
npm run dev               # API on http://localhost:5001
```

### 3. Set up the client

```bash
cd client
echo "REACT_APP_API_URL=http://localhost:5001/api" > .env
npm install
npm start                 # app on http://localhost:3000
```

Open http://localhost:3000. Click **Quick Demo** to try the app with sample data, or **Sign up** to create your own organization.

> In development, password reset and invitation emails are written to `server/.dev-mail/`. Open the `.html` file to follow the link.

## Environment variables

### Server (`server/.env`)

| Variable | Description |
| --- | --- |
| `PORT` | API port (e.g. `5001`) |
| `MONGO_URI` | MongoDB connection string |
| `ORIGIN` | Allowed client origin for CORS (e.g. `http://localhost:3000`) |
| `ACCESS_TOKEN_SECRET` | Secret used to sign JWTs |
| `TOKEN_EXPIRE_TIME` | Token lifetime (e.g. `7d`) |
| `DEMO_PASSWORD` | bcrypt hash used as the password for generated demo users |
| `CLIENT_URL` | Public client URL used in reset and invite links |
| `EMAIL_PROVIDER` | `dev`, `smtp` or `disabled` |
| `SMTP_*`, `EMAIL_FROM` | SMTP settings for production email |
| `MAX_UPLOAD_SIZE_MB` | Maximum attachment size |

`server/.env.example` lists every option, including rate-limit and storage settings.

### Client (`client/.env`)

| Variable | Description |
| --- | --- |
| `REACT_APP_API_URL` | Base URL of the API (e.g. `http://localhost:5001/api`) |
| `REACT_APP_MAX_UPLOAD_SIZE_MB` | Optional; should match the server's `MAX_UPLOAD_SIZE_MB` |

## Running tests

Tests never touch your real database. Integration tests start a temporary local `mongod` (MongoDB must be installed), or use `TEST_MONGO_URI`, which must point at a local database whose name contains `test`.

```bash
cd client && npm test                    # component and unit tests
cd server && npm run test:unit           # server unit tests
cd server && npm run test:integration    # API integration tests
```

## Roles and permissions

| Role | Can do |
| --- | --- |
| **Admin** | Everything: manage the organization, members, roles, invitations and all projects |
| **Project Manager** | Create and manage projects and board columns |
| **Member** | Create, update and comment on issues in their projects |

## Acknowledgements

ProjectHub started from the open-source [project-management-app](https://github.com/zachloh/project-management-app) by Zach Loh and has since been substantially extended with the features listed above.
