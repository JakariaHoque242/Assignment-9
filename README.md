# Assignment 9 — Category: 001 | MentorLagbe (Smart Tuition & Mentorship Platform)

## Submission Checklist

- **Admin Email:** `admin@mentorlagbe.com`
- **Admin Password:** `Admin@1234`
- **Tutor Email & Password (for quick testing):** `tutor@mentorlagbe.com` / `Tutor@1234`
- **Student Email & Password (for quick testing):** `student@mentorlagbe.com` / `Student@1234`
- **Live Site Link:** `https://mentorlagbe-client.vercel.app` *(Replace with your actual Vercel Live URL after deploying)*
- **Live Server API Link:** `https://mentorlagbe-server.vercel.app` *(Replace with your actual Vercel Server URL after deploying)*
- **GitHub Repository (Server):** https://github.com/JakariaHoque242/mentorlagbe-server
- **GitHub Repository (Client):** https://github.com/JakariaHoque242/mentorlagbe-client

---

## Project Overview

**MentorLagbe** is a full-stack role-based tuition and mentorship platform built with **Next.js 15 (App Router), TypeScript, Tailwind CSS v4, Express 5, MongoDB, BetterAuth, JWT, ImgBB, and Stripe**. It connects verified Tutors offering subject-wise batches or 1-on-1 mentorship with Students seeking personalized academic guidance, while Admins moderate tuition listings, manage user roles, and track Stripe subscription revenue.

---

## All Demo Accounts (Seeded via `npm run seed`)

| Role | Name | Email | Password | Plan |
| --- | --- | --- | --- | --- |
| **Admin** | Jakaria Rahman | `admin@mentorlagbe.com` | `Admin@1234` | Pro |
| **Tutor (Pro)** | Dr. Tanvir Ahmed | `tutor@mentorlagbe.com` | `Tutor@1234` | Pro |
| **Tutor (Free)** | Sadia Afrin | `sadia.tutor@mentorlagbe.com` | `Tutor@1234` | Free |
| **Student (Free)** | Ariful Haque | `student@mentorlagbe.com` | `Student@1234` | Free |
| **Student (Pro)** | Mehjabin Chowdhury | `mehjabin.student@mentorlagbe.com` | `Student@1234` | Pro |

> Quick-fill demo buttons for **Student**, **Tutor**, and **Admin** are also built into the `/sign-in` page for fast evaluation.

---

## Database Architecture (4 MongoDB Collections)

1. **`users`** — Accounts, roles (`student` | `tutor` | `admin`), profile photos, phone, bio, subscription `plan` (`free` | `pro`), and `bookmarkedTuitions`.
2. **`tuitions`** — Tutor tuition batches & 1-on-1 mentorships with `approvalStatus` (`pending` | `approved` | `rejected`), `isActive`, verified student `reviews`, and `averageRating`.
3. **`applications`** — Student enrollment applications with duplicate prevention, `status` (`pending` | `accepted` | `rejected`), and tutor review actions.
4. **`payments`** — Stripe Checkout subscription transaction records (`Pro Tutor $15`, `Pro Student $10`) synced idempotently via Stripe Webhook & Session Verification.

---

## Completed Requirements (Core + All 3 Challenges + All 5 Optional)

### Core Requirements
- **Git Commit History:** 14 meaningful commits on Server (req: ≥ 12) & 24 meaningful commits on Client (req: ≥ 20).
- **Environment Security:** `.env` (server) & `.env.local` (client) ignored via `.gitignore`; `.env.example` templates provided.
- **Role-Based Auth (BetterAuth + MongoDB Adapter + JWT):** Sign Up with Student/Tutor role selection, Sign In with validation & error toasts, optional Google OAuth, and reload-safe private route protection (reloading any `/dashboard/...` route never redirects logged-in users to Login).
- **Landing Page (`/`):** Hero Banner with live tuition search, 6 latest Approved & Active Featured Tuitions (equal-height cards), How MentorLagbe Works workflow, Top Subjects + Live Stats + Testimonials, and Free vs. Pro Stripe Pricing.
- **Role-Based Dashboards:**
  - **Student:** `/dashboard/student`, `/dashboard/student/my-applications` (with cancel while `pending`), `/dashboard/student/saved-tuitions`.
  - **Tutor:** `/dashboard/tutor`, `/dashboard/tutor/post-tuition` (Free max 2, Pro unlimited), `/dashboard/tutor/my-tuitions` (Edit, Delete, Active/Closed toggle), `/dashboard/tutor/applicants` (Accept/Reject).
  - **Admin:** `/dashboard/admin`, `/dashboard/admin/users` (Role management), `/dashboard/admin/tuitions` (Approve/Reject moderation), `/dashboard/admin/transactions` (Stripe revenue ledger).
  - **Shared:** `/dashboard/profile` (Update Name, Phone, Bio, Profile Photo).
- **Stripe Checkout & Webhooks:** Pro Tutor (`$15`) & Pro Student (`$10`), `/payment/success` verification, `/payment/cancel`, automatic `plan: 'pro'` upgrade, and `payments` collection logging.
- **UI Polish:** Consistent Editorial Emerald design system, responsive Navbar & Dashboard with collapsible sidebar, Footer with the official new **X** logo, custom `loading.tsx`, `not-found.tsx` (404), `error.tsx`, and `sonner` toast notifications.

### Challenge Parts (3/3 Completed)
- **Challenge 1:** Server-side Search (`title`, `subject`, `tutorName`, `location`) & Filters (`subject`, `classLevel`, `mode: Online | Offline`) on `/tuitions`.
- **Challenge 2:** Custom Express JWT & Role Middlewares (`verifyToken`, `verifyStudent`, `verifyTutor`, `verifyAdmin`).
- **Challenge 3:** Direct image file upload using the **ImgBB API** on both `/dashboard/profile` and `/dashboard/tutor/post-tuition`.

### Optional Requirements (5/5 Completed)
1. **Server-Side Pagination** using MongoDB `.skip()` and `.limit()` on `/tuitions`.
2. **Connected Data Seeding** (`npm run seed` & protected `POST /api/seed`) with 14 realistic tuitions, 8 users, connected applications, reviews, and Stripe payments.
3. **Bookmark / Saved Tuitions** for Students (`5` max on Free, Unlimited on Pro) in `/dashboard/student/saved-tuitions`.
4. **Dark / Light Theme Toggle** persisted across both landing pages and dashboards.
5. **Student Review & Rating System** allowing accepted students to submit 1–5 star ratings and feedback on `/tuitions/[id]`.

---

## Tech Stack & NPM Packages
- **Frontend:** `next` (v15), `react`, `typescript`, `tailwindcss` (v4), `better-auth`, `lucide-react`, `framer-motion`, `sonner`, `clsx`, `tailwind-merge`
- **Backend:** `express` (v5), `mongodb`, `better-auth`, `jsonwebtoken`, `stripe`, `zod`, `cors`, `helmet`, `cookie-parser`, `morgan`, `dotenv`
