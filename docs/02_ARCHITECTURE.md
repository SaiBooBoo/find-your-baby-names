# Architecture

## Tech Stack

Frontend:
- Next.js 15
- TypeScript
- TailwindCSS
- shadcn/ui

Backend:
- Next.js Route Handlers

Database:
- Supabase PostgreSQL

Hosting:
- Vercel

Authentication:
- Supabase Auth

## System Diagram

User
↓
Next.js Frontend
↓
API Layer
↓
Supabase
↓
PostgreSQL

## Design Principles

- Server Components first
- SEO first
- Mobile first
- Type safety
- Accessibility

## Folder Structure

src/
├── app
├── components
├── lib
├── hooks
├── types
├── services
└── utils