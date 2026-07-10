# LearnX

> **AI-powered personalized learning platform** with adaptive quizzes, voice interaction & intelligent tutoring.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-learnx--web.vercel.app-brightgreen?style=for-the-badge)](https://learnx-web.vercel.app)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://reactjs.org/)

---

## What is LearnX?

LearnX is a full-stack AI learning platform built to make education truly personalized. It combines an intelligent AI tutor, adaptive quiz engine, voice interaction, and memory-based conversation so every student gets a unique learning experience tailored to them.

Built as a real-world project by a 3rd year B.Tech AI & ML student — from concept to cloud deployment.

---

## Key Features

- **AI Intelligent Tutor** — Conversational AI tutor that explains concepts, answers questions, and adapts to your learning style
- **Adaptive Quiz Engine** — Quizzes that adjust difficulty based on your performance history
- **Voice Interaction** — Speak to the tutor and get spoken responses
- **Memory-Based Conversation** — The AI remembers previous sessions for continuity
- **Personalized Learning Paths** — Content recommendations based on your progress
- **Study Loop & Recovery Scoring** — Tracks weak areas and revisits them automatically
- **Docker Ready** — Fully containerized for easy local and cloud deployment

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, Next.js (App Router), TypeScript, Tailwind CSS |
| Backend | Java 17, Spring Boot, Maven |
| Database | Supabase (PostgreSQL) |
| AI/ML | Gemini API, LLM APIs, Prompt Engineering |
| Deployment | Vercel (frontend), Railway (backend), Docker |
| Other | Tavily API, YouTube API, Pexels API |

---

## Project Structure

```
LEARNX/
├── src/          # Java Spring Boot backend — API, AI integrations, domain engine
├── web/          # Next.js frontend — UI, TypeScript, deployment scripts
├── docs/         # Architecture guides, planning docs, deployment notes
├── Dockerfile    # Container configuration
└── docker-compose.yml  # Local orchestration
```

---

## Getting Started

### Prerequisites
- Java 17+
- Maven 3.9+
- Node.js 20.9+

### 1. Clone & Configure

```bash
git clone https://github.com/24b61a66c4-byte/LEARNX.git
cd LEARNX
cp .env.example .env.local
cp web/.env.example web/.env.local
```

Set these in your `.env.local`:
```
LEARNX_ENV=dev
NEXT_PUBLIC_API_URL=http://localhost:8080/api/v1
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

### 2. Start Backend
```bash
mvn spring-boot:run
```

### 3. Start Frontend
```bash
cd web
npm install
npm run dev
```

Visit `http://localhost:3000`

---

## Live Demo

**[learnx-web.vercel.app](https://learnx-web.vercel.app)**

---

## Built By

**Ranadheer Reddy Singi** — 3rd Year B.Tech AI & ML @ NMREC, Hyderabad

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://www.linkedin.com/in/ranadheer-reddy-singi)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?style=flat&logo=github)](https://github.com/24b61a66c4-byte)

---

## License

MIT — see [LICENSE](LICENSE) for details.
