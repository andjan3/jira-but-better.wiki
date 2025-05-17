## Tech Stack
- **Frontend:** Next.js, Tailwind CSS, ShadCN UI, hello-pangea/dnd (for drag-and-drop functionality)
- **Backend:** Next.js server actions and client actions, Prisma ORM
- **Database:** PostgreSQL (hosted on Neon)
- **Authentication:** NextAuth

## Project Structure

- **app/** – Next.js app directory with pages, layouts, and protected routes  
  - **protected/** – Includes directories for boards, dashboard, profile/settings, each with separate loading files and pages, plus a shared layout for rendering the sidebar.  
  - **actions/** – Backend logic separated by domain  
    (e.g., board, column, task, user, user-task actions for CRUD operations and assignments)  
  - **api/auth/** – Exports GET and POST handlers from the authentication logic module (`@/auth`), which manages login, registration, and session handling using NextAuth.  
    - **login/** – Renders the login page using the LoginForm component, which handles user input, validation, and authentication logic.  
    - **register/** – Renders the registration page using the RegisterForm component, responsible for user signup with validation and submission.  
  - **context/** – Provides a shared context for board-related data, primarily across board-components.  
  - **layout/** – Root Layout component.  
  - **page/** – Renders the landing page.  
  - **providers/** – Wraps the application with NextAuth provider.  
- **components/** – Reusable UI components, organized by feature (board, dashboard, dialogs, editor, forms, layout, popover, UI primitives etc), handling UI and interaction logic.  
- **hooks/** – Custom React hooks (e.g., drag-and-drop logic, mobile detection).  
- **lib/** – Utility functions and helpers (e.g., priority label converters, general utils).  
- **prisma/** – Prisma schema and migrations for database structure and migrations.  
- **styles/** – Global styles and CSS files.  
- **auth.config.ts, middleware.ts, providers.tsx** – Authentication configuration and middleware. The authentication uses NextAuth with a credentials provider and JWT session strategy. 

## Data Flow
1. User interacts with UI in Frontend.
2. Requests to backend actions for CRUD operations and logic.
3. Backend uses Prisma ORM with a defined schema to query and update the PostgreSQL database.
4. Authentication and session management via NextAuth.

## Deployment
- Hosted on Vercel for frontend and backend.
- PostgreSQL database hosted on Neon.

