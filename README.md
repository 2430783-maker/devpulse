# DevPulse — Incident Management System

DevPulse is a web-based incident management system that allows users to report and manage operational incidents. It includes user authentication, incident management, shared groups, permission controls, and administrative user management.

## Live Demo

- **Frontend:** https://devpulse-red.vercel.app
- **Backend API:** https://devpulse-backend-betn.onrender.com
- **API Documentation:** https://devpulse-backend-betn.onrender.com/docs

## Technologies Used

### Frontend
- React
- TypeScript
- Vite
- CSS

### Backend
- Python
- FastAPI
- Pydantic
- PostgreSQL

### Deployment and Version Control
- Vercel
- Render
- GitHub

## Features

### Incident Management
- Create, view, update, and delete incidents.
- Set incident severity: Low, Medium, High, Critical.
- Track incident status: Open, In Progress, Resolved.
- Restrict personal incident access according to ownership.

### Authentication and Sessions
- User registration and login.
- Token-based authentication.
- Token refresh and logout.
- Session management.

### Group Management and Permissions
- Create and manage shared groups.
- Add members to groups.
- Configure member permissions for viewing, creating, editing, and deleting.
- Group owners have full group-management permissions.

### Administration
- View and manage registered users.
- Change user roles.
- Ban and unban users.
- View administrative audit logs.
- Manage user sessions.

## API Documentation

The interactive API documentation is available at:

https://devpulse-backend-betn.onrender.com/docs

It documents the available authentication, incident, group, membership, permission, and administrative endpoints.

## Project Structure

```text
devpulse/
├── backend/
├── frontend/
├── docs/
├── vercel.json
├── README.md
└── LICENSE
