# Innovac Biotechnologies

Innovac is a full-stack web platform for Innovac Biotechnologies. It combines a public-facing company website with role-based portals for customers, employees, collaborators, supervisors, and administrators.

**Live deployment:** <https://innovac96.vercel.app/>  
**Website:** <https://innovacbiotech.com>

The application presents biotech services and research offerings, provides access to reagents and courses, accepts internship and workshop registrations, and manages quotes and enquiries. Authenticated portals cover projects, tasks, research, attendance, documents, messaging, notifications, applications, orders, and operational administration.

## Highlights

- Public website for services, research, reagents, internships, workshops, careers, team, and company information
- Public account registration and authentication
- Employee and collaborator portals with role-based access
- Project, task, research, attendance, document, calendar, and messaging workflows
- Internship applications and workshop registrations
- Quote requests, service enquiries, and contact forms
- Admin dashboard for website content, users, projects, operations, enquiries, roles, permissions, sessions, and audit logs
- Supabase authentication and PostgreSQL storage with row-level security
- Responsive interface built with React, Tailwind CSS, and Motion
- Lazy-loaded routes and generated XML sitemap for public pages

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite
- **Routing:** React Router
- **Styling:** Tailwind CSS 4
- **Backend and database:** Supabase, PostgreSQL
- **Authentication:** Supabase Auth
- **UI and animation:** Lucide React, Motion
- **Server utilities:** Express and Node.js scripts

## Project Structure

```text
src/
  api/           Application API helpers
  components/    Shared layouts, navigation, and UI components
  contexts/      Authentication and order/cart providers
  data/          Static website content
  lib/           Supabase and shared utility modules
  pages/         Public, account, employee, collaborator, and admin pages
  utils/         Shared frontend utilities
supabase/
  migrations/    Database migration history
  schema.sql     Database initialization and RLS policies
scripts/
  generate-sitemap.cjs  Builds public/sitemap.xml from application routes
public/          Static public assets
```

## Prerequisites

- Node.js 18 or newer
- npm or Bun
- A Supabase project

## Local Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/numairbaig/Innovac.git
   cd Innovac
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

   Or, with Bun:

   ```bash
   bun install
   ```

3. Create the local environment file:

   ```bash
   cp .env.example .env
   ```

4. Add your Supabase project credentials to `.env`:

   ```env
   VITE_SUPABASE_URL=your_supabase_project_url
   VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

   Use values from **Supabase Dashboard > Project Settings > API**. The anon key is a public client key and must not be confused with the service-role key.

5. Initialize the database by running [`supabase/schema.sql`](./supabase/schema.sql) in the Supabase SQL Editor.

   The schema creates profiles and role-specific tables for employees and collaborators, projects, tasks, research, attendance, documents, internships, applications, workshops, registrations, enquiries, quote requests, messages, notifications, calendar events, and audit logs. It also enables row-level security policies.

6. Start the development server:

   ```bash
   npm run dev
   ```

   The app is available at `http://localhost:3000`.

## Environment Variables

| Variable | Required | Description |
| --- | --- | --- |
| `VITE_SUPABASE_URL` | Yes | Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | Yes | Supabase public anon key |

Never expose a Supabase service-role key in this Vite client application or any `VITE_*` variable.

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server on port 3000 |
| `npm run build` | Generate the sitemap and create a production build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run TypeScript type checking |
| `npm run clean` | Remove generated build artifacts |

With Bun, replace `npm run` with `bun run`.

## Production Build

```bash
npm run build
npm run preview
```

The build generates `public/sitemap.xml` before compiling the Vite application into `dist/`.

## Authentication and Roles

The application uses separate entry points and route guards for each role:

- Public users: `/login`, `/signup`, `/account`
- Employees: `/employee/login`, `/employee/dashboard`
- Collaborators: `/collaborator/login`, `/collaborator/dashboard`
- Administrators: `/admin/login`, `/admin/dashboard`

Supported application roles are:

- `PUBLIC_USER`
- `EMPLOYEE`
- `COLLABORATOR`
- `SUPERVISOR`
- `ADMIN`
- `SUPER_ADMIN`

## Database

Supabase auth users are linked to profile records in `public.profiles`. Role-specific profile tables hold employee and collaborator details.

The database schema includes RLS policies for profile access, user attendance, assigned tasks, research assignments, notifications, applications, and administrator operations. Review and extend the policies in `supabase/schema.sql` before enabling production features that are not currently covered.

Database connection test files are included at the repository root:

- `test_db_conn.ts`
- `test_pg_conn.ts`
- `test_pg_poolers.ts`

## Deployment

The Vercel deployment is available at <https://innovac96.vercel.app/>.

Build the application with:

```bash
npm run build
```

Deploy the contents of `dist/` to a static hosting provider that supports SPA routing. Configure the host to rewrite application routes to `index.html`. Set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in the hosting provider's build environment.

## Contributing

1. Create a feature branch from `main`.
2. Make focused, well-tested changes.
3. Run `npm run lint` and `npm run build` before opening a pull request.
4. Keep secrets and environment-specific values out of commits.

## Repository

- Live deployment: <https://innovac96.vercel.app/> 
- Website: <https://innovacbiotech.com>
- Repository: <https://github.com/numairbaig/Innovac>
