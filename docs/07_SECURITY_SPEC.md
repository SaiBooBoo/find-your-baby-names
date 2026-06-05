# Security Specification

## Authentication

Supabase Auth

## Authorization

Role Types:
- User
- Admin

## Security Rules

- Validate all input
- Sanitize search queries
- Rate limit APIs
- CSRF protection
- Secure headers

## Secrets

Never expose:
- Supabase service key
- OpenAI keys

Store only in:
- Vercel Environment Variables