# TaskFlow — Modern Feature-Rich To-Do App

TaskFlow is a **minimalist, modern, and professional to-do app** built with **Next.js, TypeScript, Tailwind CSS, Prisma, and NextAuth**.  
It supports multi-user authentication, advanced task management, and productivity analytics.

---

## Features

- **User Authentication**  
  - Google login (NextAuth.js)  
  - User-specific tasks

- **Task Management**  
  - Add / Edit / Delete tasks  
  - Subtasks / checklists  
  - Tags / categories (color-coded)  
  - Priority levels (High / Medium / Low)  
  - Recurring tasks (daily / weekly / custom)  
  - Due dates & reminders  
  - Toggle completion / archive tasks

- **Dashboard & Analytics**  
  - Tasks completed over time  
  - Upcoming deadlines  
  - Streaks & gamification

- **UI & Theme**  
  - Minimalist, responsive design  
  - Light & Dark mode  
  - Professional dashboard layout

- **Advanced**  
  - Cloud sync via database  
  - Offline support (local caching)  
  - Push notifications (future integration)

---

## Tech Stack

- **Frontend:** Next.js (App Router) + TypeScript  
- **Styling:** Tailwind CSS + shadcn/ui / headlessui  
- **Backend:** Prisma ORM + PostgreSQL  
- **Auth:** NextAuth.js (Google OAuth)  
- **Notifications / Cron:** Node cron / serverless jobs (future)  
- **Charts & Dashboard:** Recharts / Chart.js  
- **Deployment:** Vercel (frontend + API) + Supabase / Railway (PostgreSQL)

---

## Setup & Run Locally

1. Clone the repo:

```bash
git clone https://github.com/yourusername/taskflow.git
cd taskflow
