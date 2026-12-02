
# DevPulse — Final Project Report

## 1. Project Overview

DevPulse is a web-based Incident Management System developed for CSE309. It provides incident tracking, user authentication, group collaboration, permission management, and administrative user management.

## 2. Project Links

- **Frontend:** https://devpulse-red.vercel.app
- **Backend API:** https://devpulse-backend-betn.onrender.com
- **API Documentation:** https://devpulse-backend-betn.onrender.com/docs
- **GitHub Repository:** https://github.com/2430783-maker/devpulse

## 3. Technologies Used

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

### Deployment
- Vercel
- Render
- GitHub

## 4. Implemented Features

### 4.1 Incident Management
- Create, retrieve, update, and delete incidents.
- Set incident severity: Low, Medium, High, and Critical.
- Track incident status: Open, In Progress, and Resolved.
- Restrict access to personal incidents based on ownership.

### 4.2 Authentication and Session Management
- User registration and login.
- Token-based authentication.
- Token refresh and logout.
- Session management and revocation.

### 4.3 Group Management
- Create and manage shared groups.
- Add and manage group members.
- Configure member permissions for viewing, creating, editing, and deleting.
- Group owners receive full group-management permissions.

### 4.4 Administrative Features
- View registered users.
- Search and filter users.
- Change user roles.
- Ban and unban users.
- View administrative audit logs.
- Manage user sessions.

## 5. Group-Based Permission Model

The system supports four group permission types:

| Permission | Description |
|---|---|
| View | View group resources |
| Create | Create group resources |
| Edit | Modify group resources |
| Delete | Delete group resources |

Group owners have full permissions. Other members receive permissions according to their assigned settings.

The backend includes permission checks for group-linked incident operations. The current frontend incident creation form does not expose group selection, so the complete group-linked incident workflow requires further end-to-end verification.

## 6. Testing and Verification

The following areas were checked during development:

- Backend health endpoint.
- API documentation availability.
- User authentication and access restrictions.
- Incident creation and ownership restrictions.
- Group creation and membership management.
- Group owner and member interface permissions.
- Administrative dashboard and user management interface.
- Frontend deployment and backend availability.

These checks do not imply that every possible permission combination or administrative operation has undergone exhaustive automated testing.

## 7. Deployment

The frontend is deployed using Vercel, while the FastAPI backend is deployed using Render. PostgreSQL is used for persistent backend data storage.

## 8. Conclusion

DevPulse demonstrates the development of a web-based incident management application with authentication, incident CRUD operations, group collaboration, permission management, and administrative functionality.

The project combines frontend and backend development with database integration and cloud deployment.

