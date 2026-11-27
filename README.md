<div align="center">

# 📋 Internship Applicant Tracker

**A recruitment dashboard that pulls applications from Gmail, tracks every candidate, and sends bulk emails — in one place.**

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white) ![Gmail API](https://img.shields.io/badge/Gmail_API-EA4335?style=for-the-badge&logo=gmail&logoColor=white)

### [🌐 Live Demo](https://internship-applicant-tracker.vercel.app)

</div>

---

## 📖 About

Built for an internship program that receives applications by email. Instead of digging through an inbox, the team syncs Gmail into a searchable dashboard, reviews CVs, updates each applicant's status, and replies to many candidates at once using saved templates.

## ✨ Features

- **Gmail sync** — imports applications and CV attachments straight from the inbox (Google OAuth)
- **Applicant dashboard** — sortable, filterable table with status badges and a CV preview modal
- **Live stats** — cards and charts showing totals by status
- **Bulk email** — pick recipients, choose a template, preview and send with a progress tracker and daily-limit bar
- **Reusable templates** — create and edit email templates
- **Excel export** — download the applicant list as `.xlsx`
- **Secure login** — JWT-based admin authentication

## 🛠️ Tech Stack

**Next.js** · **React** · **TypeScript** · **Tailwind CSS** · **Supabase** · **Gmail API**

## 🚀 Getting Started

```bash
git clone https://github.com/ismailkhan8585/internship-applicant-tracker.git
cd internship-applicant-tracker
npm install
# create a .env file with your keys (see below)
npm run dev
```
Then open **http://localhost:3000**.

**Environment variables:** Supabase URL/keys, Google OAuth client ID/secret and a JWT secret.

The database schema is in `supabase-schema.sql`.

## 👨‍💻 Author

**Ismail Khan** — Full-Stack Developer

[![GitHub](https://img.shields.io/badge/GitHub-ismailkhan8585-181717?style=flat-square&logo=github)](https://github.com/ismailkhan8585)

<div align="center">

⭐ If you like this project, consider giving it a star!

</div>
