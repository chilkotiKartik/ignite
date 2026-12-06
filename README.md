<div align="center">

# 🔥 IGNITE — AI-Powered Growth for Every Student

**Grow technically, emotionally, and socially with AI-guided mentorship, career simulation, missions, and team incubation.**

[![Next.js](https://img.shields.io/badge/Next.js-15-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![License](https://img.shields.io/badge/License-MIT-22C55E?style=flat-square)](LICENSE)

</div>

---

## 📌 Overview

**IGNITE** is an AI-assisted student growth and innovation platform built with Next.js App Router, combining personalized skill roadmaps, emotional check-ins, interactive mentor matching, and student venture incubation.

## ✨ App Modules

| Route | Feature | Description |
|---|---|---|
| `/dashboard` | **Student Dashboard** | Progress tracking, analytics, and personalized recommendations |
| `/career-simulator` | **Career Simulator** | Explore career trajectories and role readiness |
| `/mentors` | **AI Mentorship** | `MentorMatchingAlgorithm`, `MentorPersonalityCustomizer`, and voice interaction |
| `/missions` & `/skills` | **Missions & Skills** | Skill visualization and challenge-based progression |
| `/incubation` & `/teams` | **Incubation & Teams** | Collaborator discovery and early-stage project incubation |
| `/journal` & `/time-capsule` | **Journal & Time Capsule** | Mood-aware student reflection (`EmotionModeSwitcher`) |

## 🚀 Getting Started

```bash
pnpm install        # or npm install
pnpm dev            # http://localhost:3000
```

Production build:

```bash
pnpm build && pnpm start
```

## 📂 Project Structure

```text
.
├── app/            # Next.js routes (dashboard, career-simulator, mentors, missions, skills, teams, incubation)
├── components/     # AI models, chatbot assistant, emotion & language providers, Radix UI primitives
├── hooks/          # Custom React hooks
├── lib/            # Shared utilities
└── styles/         # Global CSS & Tailwind setup
```
