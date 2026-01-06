# FlowTrack
✅ FlowTrack – Agile Work Management System

FlowTrack is a full-stack agile project and task management system designed to help teams plan, track, and manage work efficiently using Kanban-style workflows.

The platform supports secure authentication, role-based access, drag-and-drop task management, and scalable REST APIs, demonstrating real-world full-stack software engineering practices.

🚀 Features

Secure user authentication and authorization

Project and workspace management

Issue and task tracking

Kanban boards with drag-and-drop support

Task status transitions (To Do, In Progress, Done)

User assignment and ownership

Advanced filtering and search

Role-based access control

RESTful backend services

🧩 Tech Stack
Frontend

React

TypeScript

Styled Components

Drag-and-drop UI interactions

Backend

Node.js

Express.js

REST APIs

JWT Authentication

Database

PostgreSQL

Relational schema design

Tooling & DevOps

Git & GitHub

Docker (optional)

Postman for API testing

🏗️ Architecture Overview
Frontend (React + TypeScript)
      |
      | REST API
      v
Backend (Node.js + Express)
      |
      | ORM / SQL Queries
      v
PostgreSQL Database


The frontend handles UI interactions and state management.
The backend manages authentication, business logic, and database operations.
PostgreSQL stores structured data related to users, projects, tasks, and workflows.

🔐 Authentication & Authorization

Users authenticate via login or registration

Backend issues a JWT token

Token is attached to API requests

Middleware validates token and user role

Protected routes enforce access control

🗂️ Project Structure
flowtrack/
├── client/               # React + TypeScript frontend
├── server/               # Node.js backend
│   ├── routes/           # API endpoints
│   ├── controllers/      # Business logic
│   ├── models/           # Database models
│   ├── middleware/       # Auth & validation
│   └── app.ts
├── database/             # DB configuration & migrations
├── docker-compose.yml
└── README.md

▶️ Getting Started
Prerequisites

Node.js (v16+)

PostgreSQL

npm or yarn

Installation
git clone https://github.com/your-username/flowtrack.git
cd flowtrack

Backend Setup
cd server
npm install
npm run dev

Frontend Setup
cd client
npm install
npm start

🧪 Sample API Endpoints
POST   /api/auth/login
POST   /api/auth/register
GET    /api/projects
POST   /api/projects
GET    /api/issues
POST   /api/issues
PUT    /api/issues/:id
DELETE /api/issues/:id

📈 Enhancements Implemented / Planned
Performance & Scale

Pagination for project and issue lists

Database indexing for faster queries

Security

Role-based permissions (Admin / Member)

API input validation and sanitization

Product & UX

Activity logs and audit history

Notifications and comments

Dark mode UI

DevOps

Dockerized deployment

CI/CD using GitHub Actions

Cloud deployment (AWS / Render)

🎯 Learning Outcomes

Designing scalable REST APIs

Managing complex UI state with React

Implementing Kanban workflows

Role-based access control

Relational data modeling

Full-stack debugging and optimization

⚠️ Attribution & Disclaimer

This project is based on an open-source Jira-style reference implementation and has been extended and customized with additional features, refactoring, and architectural improvements for learning and professional demonstration purposes.

📄 License

MIT License
