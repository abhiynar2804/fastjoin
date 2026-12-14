# 🚀 FastJoin

> **A modern Placement & Internship Management Platform built with Next.js, TypeScript, Prisma, PostgreSQL, and Auth.js.**

FastJoin is a full-stack web application that simplifies the placement and internship process for students, recruiters, and administrators, covering job posting, applications, and application tracking.

> 🚧 **Project Status:** Active Development

---

## ✨ Features

### 👨‍🎓 Student
- Email and password authentication
- Personalized dashboard
- Profile with education, skills, and portfolio links
- Browse jobs and internships
- Save jobs
- Apply for jobs and track application status
- Resume upload (PDF, up to 5 MB) to private storage

### 🏢 Recruiter
- Recruiter dashboard
- Create and view job posts
- Review applicants, their profiles, and resumes
- Update application status: Applied, Under Review, Shortlisted, Rejected, Selected

### 👨‍💼 Admin
- Platform overview dashboard
- Search and manage students and recruiters
- Activate or deactivate accounts *(sign-in enforcement is on the roadmap)*
- Open, close, and delete job posts *(jobs with applications or saves cannot be deleted yet)*

### 🎨 General
- Role-based portals
- Light and dark themes

---

## 🛠 Tech Stack

| Layer | Technology |
| --- | --- |
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| Styling | Tailwind CSS 4, Lucide icons |
| Backend | Next.js Route Handlers, Zod |
| Authentication | Auth.js (NextAuth v5 beta), bcrypt |
| Database | PostgreSQL (Neon), Prisma 6 |
| File storage | Vercel Blob |

---

## 📂 Project Structure

```
fastjoin/
├── app/          # Pages and API routes
├── components/   # UI components by role
├── lib/          # Auth helpers, Prisma client, validation
├── prisma/       # Schema and migrations
├── public/       # Static assets
├── types/        # Type declarations
└── auth.ts       # Auth.js configuration
```

See [PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md) for details.

---

## 🚀 Getting Started

### Prerequisites

- Node.js 20.9 or later
- A PostgreSQL database (for example, Neon)
- A Vercel Blob store with private access

### Installation

```bash
git clone https://github.com/abhiynar2804/fastjoin.git
cd fastjoin
npm install
```

### Environment variables

Create a `.env` file in the project root:

```env
DATABASE_URL=
AUTH_SECRET=
BLOB_READ_WRITE_TOKEN=
```

You can generate `AUTH_SECRET` with `npx auth secret` or `openssl rand -base64 32`.

### Database setup

```bash
npx prisma generate
npx prisma migrate deploy
```

### Run the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Create an admin account

Admin accounts cannot be created from the signup page. Sign up as a normal user, run `npx prisma studio`, change that user's `role` to `ADMIN`, then log out and log in again.

### Scripts

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run start` | Run the production build |
| `npm run lint` | Run ESLint |

---

## 🗺 Roadmap

### Next up: security and stability
- Block deactivated users from signing in
- Remove sensitive fields from API responses
- Require admin approval for recruiter accounts
- Stricter input validation and role checks
- Automated tests and CI

### Planned features
- Working job search and filters for students
- Edit, open, and close jobs from the recruiter portal
- Remove saved jobs
- Password reset and email verification
- Email notifications for application updates

---

## 🔭 Future Scope

- **Smarter hiring:** resume parsing, AI-powered resume review, job recommendations, and skill-gap suggestions
- **Placement operations:** eligibility criteria, interview scheduling, and placement drive management
- **Company presence:** company profiles and verified recruiters
- **Insights:** analytics dashboards and exportable placement reports
- **Scale:** support for multiple colleges and a mobile-friendly installable app

---

## 📸 Screenshots

> Screenshots will be added as development progresses.

---

## 🤝 Contributing

Contributions, suggestions, and feedback are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Open a Pull Request

---

## 📄 License

All rights reserved.

This project is an independently developed academic/project implementation. The source code may not be copied, modified, distributed, or used commercially without permission from the project owner.

Third-party libraries, frameworks, and services used by this project remain subject to their respective licenses and terms.

---

## 👨‍💻 Developer

**Abhay Narkhede**

- GitHub: https://github.com/abhiynar2804
- LinkedIn: https://www.linkedin.com/in/abhay-narkhede-016376282

---

⭐ If you like this project, consider giving it a star!
