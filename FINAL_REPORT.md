# Independent University, Bangladesh

## CSE309 -- Web Application & Internet

# Final Project Submission Report

**Project:** DevPulse -- Incident Management System\
**Submitted by:** Kumkum Ferdous\
**Student ID:** 2430783\
**Section:** 5\
**Team:** Individual Project\
**Submitted to:** Sayef Reyadh, Adjunct Lecturer, Department of Computer
Science & Engineering\
**Semester:** Autumn 2026\
**Submission date:** 28 November 2026

**Live application:** <https://devpulse-red.vercel.app>\
**GitHub repository:** <https://github.com/2430783-maker/devpulse>\
**Backend API:** <https://devpulse-backend-betn.onrender.com>\
**API documentation:** <https://devpulse-backend-betn.onrender.com/docs>

------------------------------------------------------------------------

## Table of Contents

-   [1. Executive Summary](#1-executive-summary)
    -   [1.1 Project Overview](#11-project-overview)
    -   [1.2 Development Since the Mid
        Assessment](#12-development-since-the-mid-assessment)
    -   [1.3 Project Links](#13-project-links)
-   [Part A -- Product Requirements Document
    (PRD)](#part-a--product-requirements-document-prd)
    -   [A1. Problem Statement](#a1-problem-statement)
    -   [A2. Users and Roles](#a2-users-and-roles)
    -   [A3. Goals and Success Measures](#a3-goals-and-success-measures)
    -   [A4. Scope and Non-Goals](#a4-scope-and-non-goals)
    -   [A5. User Stories](#a5-user-stories)
-   [Part B -- Software Requirements Specification
    (SRS)](#part-b--software-requirements-specification-srs)
    -   [B1. Introduction and
        Terminology](#b1-introduction-and-terminology)
    -   [B2. Functional Requirements](#b2-functional-requirements)
    -   [B3. Non-Functional
        Requirements](#b3-non-functional-requirements)
    -   [B4. Roles and Permission
        Matrix](#b4-roles-and-permission-matrix)
    -   [B5. Use Cases](#b5-use-cases)
    -   [B6. Acceptance Criteria](#b6-acceptance-criteria)
    -   [B7. Requirements Traceability](#b7-requirements-traceability)
-   [Part C -- Technical Design Document
    (TDD)](#part-c--technical-design-document-tdd)
    -   [C1. Technology Stack](#c1-technology-stack)
    -   [C2. System Architecture](#c2-system-architecture)
    -   [C3. Application Structure](#c3-application-structure)
    -   [C4. Data Model](#c4-data-model)
    -   [C5. API Design](#c5-api-design)
    -   [C6. Authentication Design](#c6-authentication-design)
    -   [C7. Authorisation Design](#c7-authorisation-design)
    -   [C8. Admin Dashboard](#c8-admin-dashboard)
    -   [C9. Security Considerations](#c9-security-considerations)
    -   [C10. Deployment](#c10-deployment)
    -   [C11. Testing](#c11-testing)
-   [Part D -- Application Evidence](#part-d--application-evidence)
-   [Part E -- Project Management and
    Conclusion](#part-e--project-management-and-conclusion)
    -   [E1. Running and Testing the
        Project](#e1-running-and-testing-the-project)
    -   [E2. Version Control and GitHub](#e2-version-control-and-github)
    -   [E3. Limitations](#e3-limitations)
    -   [E4. Future Work](#e4-future-work)
    -   [E5. Libraries, Platforms and
        References](#e5-libraries-platforms-and-references)
-   [Appendix -- Demo Accounts and
    Video](#appendix--demo-accounts-and-video)
-   [Conclusion](#conclusion)

------------------------------------------------------------------------

# 1. Executive Summary

## 1.1 Project Overview

DevPulse is a web-based incident management application designed to
provide a centralised place to create, organise and manage incident
records. It supports individual incident management, group collaboration
and access control through roles and permissions. Administrative users
can manage accounts and review important administrative activities.

The application uses React and TypeScript for the frontend, FastAPI for
the backend, and Supabase PostgreSQL for persistent data storage. The
frontend is deployed on Vercel, while the backend API is deployed on
Render.

## 1.2 Development Since the Mid Assessment

The initial incident-management functionality was extended with the
following features:

-   User registration, login and logout.
-   JWT-based authentication and refresh-token rotation.
-   Role-based access control and resource-ownership checks.
-   Group management with member-specific permissions.
-   Administrative user management and role changes.
-   Account ban and unban functionality.
-   Session management and administrative session revocation.
-   Audit logging and CSV export.

## 1.3 Project Links

  ---------------------------------------------------------------------------------------
  Resource                            Link
  ----------------------------------- ---------------------------------------------------
  GitHub repository                   <https://github.com/2430783-maker/devpulse>

  Deployed frontend                   <https://devpulse-red.vercel.app>

  Backend API                         <https://devpulse-backend-betn.onrender.com>

  API documentation                   <https://devpulse-backend-betn.onrender.com/docs>

  Demonstration video                 Add the final video link or file reference
  ---------------------------------------------------------------------------------------

**Figure 1.** DevPulse running on the deployed frontend.\
*Evidence: add the deployed application screenshot.*

------------------------------------------------------------------------

# Part A -- Product Requirements Document (PRD)

## A1. Problem Statement

Incident information can become difficult to manage when it is scattered
across different platforms or informal communication channels. Users may
have trouble tracking incident status, ownership and updates.
Collaboration also requires a reliable permission system so that users
can access only the resources they are authorised to use.

DevPulse addresses these needs by providing a centralised application
for incident records, group collaboration and access management.

## A2. Users and Roles

  -----------------------------------------------------------------------
  Role                                Main responsibility
  ----------------------------------- -----------------------------------
  Visitor                             Register or log in

  User                                Manage personal incident records

  Group member                        Access group resources according to
                                      assigned permissions

  Group owner                         Manage group membership and member
                                      permissions

  Administrator                       Manage user accounts, roles and
                                      sessions, and review administrative
                                      activity
  -----------------------------------------------------------------------

## A3. Goals and Success Measures

  -----------------------------------------------------------------------
  Goal                                Success measure
  ----------------------------------- -----------------------------------
  Authentication                      Users can register and log in

  Incident management                 Users can perform permitted
                                      incident CRUD operations

  Access control                      Unauthorised requests are rejected

  Group collaboration                 Group-member permissions are
                                      enforced

  Administration                      Administrators can manage user
                                      accounts

  Accountability                      Important administrative actions
                                      are recorded
  -----------------------------------------------------------------------

## A4. Scope and Non-Goals

### In scope

-   User registration and authentication.
-   Session and refresh-token management.
-   Incident creation, retrieval, updating and deletion.
-   Role-based access control.
-   Resource-ownership checks.
-   Group membership and member-level permissions.
-   Administrative user management.
-   Audit logging and CSV export.
-   Deployment of the frontend and backend.

### Out of scope

-   Third-party integrations such as Slack or Jira.
-   Real-time notifications.
-   Email verification and password recovery.
-   Automated incident escalation.

### Constraints

The project was developed individually within the course timeline using
hosted frontend, backend and database services.

## A5. User Stories

  -----------------------------------------------------------------------
  ID                                  User story
  ----------------------------------- -----------------------------------
  US-01                               As a visitor, I want to register an
                                      account.

  US-02                               As a user, I want to log in and
                                      access my records.

  US-03                               As a user, I want to create and
                                      update incidents.

  US-04                               As a user, I want to delete
                                      incidents I own.

  US-05                               As a group member, I want to access
                                      group resources for which I have
                                      permission.

  US-06                               As a group owner, I want to manage
                                      member permissions.

  US-07                               As an administrator, I want to
                                      search for users.

  US-08                               As an administrator, I want to
                                      change user roles.

  US-09                               As an administrator, I want to ban
                                      or unban users.

  US-10                               As an administrator, I want to
                                      revoke user sessions.

  US-11                               As an administrator, I want to
                                      review administrative activity.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# Part B -- Software Requirements Specification (SRS)

## B1. Introduction and Terminology

This section describes the principal functional and non-functional
requirements of DevPulse.

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  JWT                                 JSON Web Token

  Access token                        Token presented when making
                                      protected API requests

  Refresh token                       Token used to obtain a renewed
                                      authentication session

  RBAC                                Role-Based Access Control

  Permission                          Authorisation to perform a
                                      particular action

  Audit log                           Record of important system or
                                      administrative activities
  -----------------------------------------------------------------------

## B2. Functional Requirements

  -----------------------------------------------------------------------
  ID                                  Requirement
  ----------------------------------- -----------------------------------
  FR-AUTH-01                          The system shall allow users to
                                      register and log in.

  FR-AUTH-02                          The system shall securely hash user
                                      passwords.

  FR-AUTH-03                          The system shall issue and refresh
                                      access tokens.

  FR-AUTH-04                          The system shall support logout and
                                      session management.

  FR-RBAC-01                          The system shall enforce role-based
                                      permissions.

  FR-RBAC-02                          The system shall check resource
                                      ownership where required.

  FR-RBAC-03                          The system shall enforce
                                      group-level permissions.

  FR-ADM-01                           The system shall allow
                                      administrators to view users.

  FR-ADM-02                           The system shall support user
                                      searching and filtering.

  FR-ADM-03                           The system shall allow authorised
                                      role changes and account bans.

  FR-ADM-04                           The system shall support session
                                      revocation.

  FR-ADM-05                           The system shall record
                                      administrative activities.

  FR-DOMAIN-01                        The system shall support incident
                                      creation and retrieval.

  FR-DOMAIN-02                        The system shall support incident
                                      updating and deletion.

  FR-DOMAIN-03                        The system shall track incident
                                      severity and status.
  -----------------------------------------------------------------------

## B3. Non-Functional Requirements

  -----------------------------------------------------------------------
  Category                            Requirement
  ----------------------------------- -----------------------------------
  Security                            Passwords must not be stored in
                                      plaintext.

  Security                            Protected endpoints must require
                                      authentication.

  Reliability                         Application data must persist in
                                      the database.

  Usability                           The application must provide a
                                      browser-based interface.

  Performance                         User lists must support pagination.

  Maintainability                     Backend functionality must be
                                      organised into separate modules.
  -----------------------------------------------------------------------

## B4. Roles and Permission Matrix

The following matrix summarises the intended access model. Group-member
access is permission-dependent. Administrative access does not
automatically grant group-owner permissions.

  ----------------------------------------------------------------------------------
  Feature          Visitor         User       Group member  Group owner        Admin
  ----------- ------------ ------------ ------------------ ------------ ------------
  Register /           Yes          Yes                Yes          Yes          Yes
  log in                                                                

  Manage own            No          Yes    Yes, subject to Yes, subject No automatic
  incidents                                  ownership and to ownership       access
                                                     rules    and rules 

  Access                No           No   Permission-based         Yes, No automatic
  group                                                    according to       access
  resources                                                 group rules 

  Manage                No           No                 No          Yes No automatic
  group                                                                       access
  members                                                               

  Manage                No           No                 No           No          Yes
  users                                                                 

  Revoke user           No           No                 No           No          Yes
  sessions                                                              
  ----------------------------------------------------------------------------------

### Group permissions

  Permission     Purpose
  -------------- ----------------------------
  `can_view`     View group resources
  `can_create`   Create group resources
  `can_edit`     Edit permitted resources
  `can_delete`   Delete permitted resources

Group owners manage group membership and the permissions assigned to
members. The exact enforcement rules should correspond to the
implemented backend permission checks.

### Administrative rules

Administrative operations are restricted to authorised administrators.
Role changes, account bans and session revocations are recorded in the
audit log. Administrative access does not automatically grant
group-owner permissions.

## B5. Use Cases

  -----------------------------------------------------------------------
  Use case                Actor                   Description
  ----------------------- ----------------------- -----------------------
  Register / log in       Visitor / user          Submits account details
                                                  or credentials to
                                                  access the application

  Create incident         User                    Submits a new incident
                                                  record

  Update incident         User                    Updates an incident
                                                  they are authorised to
                                                  manage

  Manage permissions      Group owner             Changes a group
                                                  member's permissions

  Ban user                Administrator           Changes a user's
                                                  account access status

  View audit log          Administrator           Reviews recorded
                                                  administrative
                                                  activities
  -----------------------------------------------------------------------

**Figure 2.** Use case diagram.\
*Evidence: add the use case diagram.*

## B6. Acceptance Criteria

  -----------------------------------------------------------------------
  ID                                  Expected result
  ----------------------------------- -----------------------------------
  AC-01                               Invalid login credentials are
                                      rejected.

  AC-02                               Unauthenticated users cannot access
                                      protected endpoints.

  AC-03                               Users cannot access another user's
                                      private records without
                                      authorisation.

  AC-04                               Users without the required group
                                      permissions cannot perform
                                      restricted actions.

  AC-05                               Administrators can revoke selected
                                      sessions.

  AC-06                               Administrative actions appear in
                                      the audit log.
  -----------------------------------------------------------------------

## B7. Requirements Traceability

  Requirement    Implementation area             Evidence reference
  -------------- ------------------------------- --------------------
  FR-AUTH-01     Authentication routes           S2
  FR-AUTH-04     Refresh and session endpoints   S3
  FR-RBAC-02     Incident ownership checks       S4
  FR-RBAC-03     Group permission checks         S5
  FR-ADM-01      Admin user interface            S6
  FR-ADM-04      Session revocation endpoint     S7
  FR-ADM-05      Audit-log endpoint              S8
  FR-DOMAIN-01   Incident API                    S9

*The evidence references above should be matched to the final
screenshots or test records included in Part D.*

------------------------------------------------------------------------

# Part C -- Technical Design Document (TDD)

## C1. Technology Stack

  Component            Technology            Purpose
  -------------------- --------------------- ---------------------------------------
  Frontend framework   React                 User interface
  Frontend language    TypeScript            Frontend development
  Build tool           Vite                  Development and production builds
  Backend framework    FastAPI               REST API
  Backend language     Python                Backend implementation
  Database             Supabase PostgreSQL   Persistent data storage
  Authentication       JWT                   Authentication for protected requests
  Password hashing     `pwdlib` / Argon2id   Password protection
  Frontend hosting     Vercel                Frontend deployment
  Backend hosting      Render                API deployment
  Version control      GitHub                Source-code management

## C2. System Architecture

DevPulse follows a client-server architecture. The browser loads the
React frontend, which communicates with the FastAPI backend through API
requests. The backend handles authentication, authorisation, application
logic and database operations. Application data is stored in Supabase
PostgreSQL.

**Figure 3.** System architecture diagram.\
*Evidence: add the architecture diagram.*

## C3. Application Structure

The backend is organised into modules for API routes, authentication,
administrative operations, group management and database interaction.

The frontend contains the React application, pages, reusable components
and API communication logic.

**Figure 4.** Backend folder structure.\
*Evidence: add a screenshot or repository tree.*

**Figure 5.** Frontend folder structure.\
*Evidence: add a screenshot or repository tree.*

## C4. Data Model

The database stores information required for:

-   User accounts and roles.
-   Incident records and ownership.
-   Groups and group members.
-   Individual group permissions.
-   Refresh-token sessions.
-   Administrative audit logs.

**Figure 6.** Entity Relationship Diagram (ERD).\
*Evidence: add the ERD generated from the implemented database schema.*

For accuracy, the final ERD and accompanying description should use the
actual table names, columns, keys and relationships in the deployed
schema.

## C5. API Design

The backend exposes REST endpoints through FastAPI. The API
documentation is available at:

<https://devpulse-backend-betn.onrender.com/docs>

The application endpoints use the `/api/v1/` prefix.

  ---------------------------------------------------------------------------------
  Method                  Endpoint                          Description
  ----------------------- --------------------------------- -----------------------
  `POST`                  `/api/v1/auth/register`           Register a new user

  `POST`                  `/api/v1/auth/login`              Authenticate a user and
                                                            issue tokens

  `POST`                  `/api/v1/auth/refresh`            Rotate the refresh
                                                            token and issue a new
                                                            access token

  `POST`                  `/api/v1/auth/logout`             Revoke the current
                                                            session

  `GET`                   `/api/v1/incidents`               List incidents
                                                            accessible to the
                                                            current user

  `POST`                  `/api/v1/incidents`               Create an incident
                                                            record

  `GET`                   `/api/v1/incidents/{id}`          Retrieve incident
                                                            details

  `PUT`                   `/api/v1/incidents/{id}`          Update an incident

  `DELETE`                `/api/v1/incidents/{id}`          Delete an incident

  `GET`                   `/api/v1/groups`                  List groups available
                                                            to the current user

  `POST`                  `/api/v1/groups/{id}/members`     Manage group membership
                                                            and permissions

  `GET`                   `/api/v1/admin/users`             List and search users
                                                            (admin only)

  `PATCH`                 `/api/v1/admin/users/{id}/role`   Update a user's role
                                                            (admin only)

  `POST`                  `/api/v1/admin/users/{id}/ban`    Ban or unban a user
                                                            (admin only)

  `GET`                   `/api/v1/admin/sessions`          List sessions (admin
                                                            only)

  `DELETE`                `/api/v1/admin/sessions/{id}`     Revoke a session (admin
                                                            only)

  `GET`                   `/api/v1/admin/audit-logs`        Retrieve administrative
                                                            audit logs (admin only)
  ---------------------------------------------------------------------------------

*Endpoint names and methods in this table should be checked against the
live OpenAPI documentation before submission.*

## C6. Authentication Design

DevPulse uses JWT-based authentication.

After a successful login, the backend issues an access token and
establishes a refresh-token session. The access token is presented with
protected API requests. When the access token expires, the refresh
process can issue a new access token.

Refresh tokens are rotated, and session information is stored so that
sessions can be managed and revoked.

Password protection uses Argon2id hashing with HMAC-SHA256 pepper
preprocessing.

The refresh token is stored in an HTTP-only cookie with `Secure` and
`SameSite` settings. The access token is used for authenticated API
requests.

**Figure 7.** JWT authentication sequence diagram.\
*Evidence: add the sequence diagram.*

**Figure 8.** Login and refresh request evidence, with tokens and
sensitive values masked.

## C7. Authorisation Design

DevPulse combines role-based access control with resource-ownership and
group-permission checks.

When a protected request is received, the backend verifies the user's
authentication and determines whether the user is authorised to perform
the requested action. Depending on the resource and operation, the
backend also checks ownership and group membership.

Group-level permissions include:

-   `can_view`
-   `can_create`
-   `can_edit`
-   `can_delete`

These checks prevent users from performing actions for which they have
not been granted permission.

**Figure 9.** Authorisation flow diagram.\
*Evidence: add the authorisation flow diagram.*

## C8. Admin Dashboard

The administrative functionality provides tools for managing application
users and reviewing important administrative operations.

The implemented administrative features include:

-   User listing and search.
-   Filtering and pagination.
-   Role changes.
-   Ban and unban operations.
-   Viewing user sessions.
-   Revoking selected sessions.
-   CSV export.
-   Audit-log access.

Administrative actions such as role changes, account bans and session
revocation are recorded.

**Figure 10.** Admin user management page.\
**Figure 11.** Admin session management page.\
**Figure 12.** Audit-log evidence.\
*Add the corresponding screenshots. Mask personal data and credentials
where appropriate.*

## C9. Security Considerations

  -----------------------------------------------------------------------
  Potential threat                    Protection implemented
  ----------------------------------- -----------------------------------
  Password exposure                   Argon2id password hashing

  Unauthorised API access             JWT authentication on protected
                                      endpoints

  Access to another user's data       Resource-ownership checks

  Privilege escalation                Server-side role and permission
                                      checks

  Stolen refresh session              Session tracking, refresh-token
                                      rotation and revocation

  Exposed configuration               Environment-based configuration

  Unauthorised group actions          Group-level permission checks
  -----------------------------------------------------------------------

These controls reduce common application risks, but they do not replace
a comprehensive security assessment. The scope of testing is described
in Section C11.

## C10. Deployment

The frontend and backend are deployed separately.

-   **Frontend:** Vercel
-   **Backend:** Render
-   **Database:** Supabase PostgreSQL

Deployment links:

-   Frontend: <https://devpulse-red.vercel.app>
-   Backend: <https://devpulse-backend-betn.onrender.com>
-   API documentation: <https://devpulse-backend-betn.onrender.com/docs>

**Figure 13.** Frontend deployment configuration.\
**Figure 14.** Backend deployment configuration.\
**Figure 15.** FastAPI documentation in the deployed environment.

## C11. Testing

Testing was performed using automated backend tests, the FastAPI
documentation interface and manual application testing.

The backend test suite covered:

-   Health endpoint availability.
-   Rejection of unauthenticated incident requests.
-   Incident CRUD operations.
-   Invalid input handling.
-   Updates to nonexistent incidents.
-   Incident ownership restrictions.

The frontend production build was also checked.

A manual session-revocation test was performed. An administrator viewed
a user's sessions, revoked a selected session and checked that the
session list was updated. The corresponding administrative activity was
also checked in the audit log.

  Test                                  Result
  ------------------------------------- -------------------
  Health endpoint                       Passed
  Unauthenticated incident access       Passed
  Incident CRUD                         Passed
  Invalid data handling                 Passed
  Nonexistent incident update           Passed
  Ownership restriction                 Passed
  Frontend production build             Passed
  Session revocation and audit record   Manually verified

**Figure 16.** Automated backend test execution results.\
**Figure 17.** Session revocation result.\
*Add the test output and relevant application evidence.*

------------------------------------------------------------------------

# Part D -- Application Evidence

Screenshots in this section should be captured from the deployed
application or the relevant test environment. Passwords, access tokens,
refresh tokens, private user information and other sensitive values must
be hidden.

## D1. User Interface

**Figure 18.** User registration and authentication interface.\
**Figure 19.** Incident management interface.\
**Figure 20.** Incident record management.\
**Figure 21.** Group membership and permission management.

## D2. Security Behaviour

**Figure 22.** Authenticated API request.\
**Figure 23.** Token refresh and session handling.

## D3. Admin Dashboard

**Figure 24.** Administrative user management.\
**Figure 25.** Administrative account controls.\
**Figure 26.** Administrative session management.\
**Figure 27.** Recorded administrative activities.\
**Figure 28.** Exported administrative data.

## D4. Deployment

**Figure 29.** Frontend production deployment.\
**Figure 30.** Backend deployment.\
**Figure 31.** FastAPI documentation.

## D5. Tests

**Figure 32.** Backend test execution results.

------------------------------------------------------------------------

# Part E -- Project Management and Conclusion

## E1. Running and Testing the Project

The project requires Python, Node.js, npm and access to the configured
PostgreSQL database. The backend and frontend are maintained separately.

### Backend setup

1.  Clone the repository.
2.  Install the Python dependencies.
3.  Configure the required environment variables.
4.  Start the FastAPI application.
5.  Open the API documentation to test the endpoints.

### Frontend setup

1.  Install the Node.js dependencies using npm.
2.  Configure the backend API address.
3.  Start the Vite development server.
4.  Open the application in a browser.

The deployed application can also be accessed through the frontend URL
listed in Section 1.3.

For reproducibility, add the exact commands and environment-variable
names from the repository's current README and configuration files
before treating this section as a complete setup guide. Do not include
secret values.

## E2. Version Control and GitHub

Development was managed using GitHub and feature branches. Separate
branches and pull requests were used to organise major additions and
integrate work into the main branch.

  Feature area      Development work
  ----------------- --------------------------------------------------
  Authentication    Registration, login and session management
  PostgreSQL        Database integration
  Admin dashboard   User management and administrative functionality
  Groups            Group membership and permissions
  Integration       Merging feature branches into the main branch

Repository: <https://github.com/2430783-maker/devpulse>

## E3. Limitations

Some functionality described in the original planning documents was not
completed within the project timeline. The final implementation focuses
on authentication, incident management, group permissions and
administrative user management.

Further work is needed to expand automated security testing and improve
coverage of additional requirements, particularly features that were
planned but not implemented.

## E4. Future Work

Possible improvements include:

-   Expanding automated tests for authentication and permissions.
-   Adding password recovery and email verification.
-   Improving administrative monitoring.
-   Adding incident notifications.
-   Improving the user interface and overall responsiveness.
-   Adding integrations with external incident-management tools.

## E5. Libraries, Platforms and References

  Resource               Purpose
  ---------------------- -------------------------------
  React                  Frontend development
  TypeScript             Frontend programming
  Vite                   Frontend build tool
  FastAPI                Backend API
  Python                 Backend programming
  Supabase PostgreSQL    Database
  `pwdlib` / Argon2id    Password hashing
  GitHub                 Version control
  Vercel                 Frontend hosting
  Render                 Backend hosting
  Swagger UI / OpenAPI   API documentation and testing

### Technical references

-   JSON Web Token (JWT), RFC 7519:
    <https://www.rfc-editor.org/rfc/rfc7519>
-   FastAPI documentation: <https://fastapi.tiangolo.com/>
-   React documentation: <https://react.dev/>
-   PostgreSQL documentation: <https://www.postgresql.org/docs/>
-   Vite documentation: <https://vite.dev/guide/>
-   TypeScript documentation: <https://www.typescriptlang.org/docs/>

------------------------------------------------------------------------

# Appendix -- Demo Accounts and Video

**Video demonstration:** Add the final demonstration video link or
repository/file reference.

If test accounts are required by the instructor, document demo accounts
here. Use dedicated demo accounts and do not publish real passwords,
access tokens, refresh tokens or other credentials in the public
repository.

**Figure 33.** Demo account roles and group-permission configuration,
with passwords hidden.

------------------------------------------------------------------------

# Conclusion

DevPulse was developed as an incident management application with
authentication, access control, group collaboration and administrative
functionality. The project progressed from its initial
incident-management scope into a more complete web application with
separately deployed frontend and backend services.

The development process provided practical experience in frontend and
backend development, REST API design, database integration,
authentication, authorisation, deployment, testing and version control.
The application also demonstrates how role-based access, ownership
checks and group-level permissions can be combined to control access to
shared resources.

Further development can improve automated security-test coverage,
complete additional planned functionality and introduce integrations and
notifications. Overall, DevPulse provided an opportunity to design,
implement, test and deploy a full-stack web application within the
course timeline.
