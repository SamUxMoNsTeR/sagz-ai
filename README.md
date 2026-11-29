# Sagz AI

A React + Vite social inbox starter using Supabase Auth and Postgres.

## Run locally

1. Install Node.js 20 or newer.
2. Copy `.env.example` to `.env.local`.
3. Add your Supabase project URL and publishable (anon) key.
4. Run `npm install`, then `npm run dev`.

## Current scope

- Supabase email sign-up and sign-in
- Per-user social account records for Instagram and WhatsApp
- Conversation and message data views
- Per-account opt-in automation settings
- Responsive dark dashboard

## Important integration status

Adding an account in the dashboard currently creates a workspace record only. It does **not** authenticate with Instagram or WhatsApp, receive messages, or send replies. Those capabilities require approved Meta platform app configuration, OAuth permissions, webhook endpoints, and a secure server-side AI provider integration. Automatic replies remain disabled by default and must not be enabled until the real channel integration is connected and tested.

Never place a Supabase service-role key, Meta app secret, or AI provider secret in browser code. Configure public Supabase URL and publishable key as frontend environment variables; keep all secrets server-side.

## Build

`npm run build`
