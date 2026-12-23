# Visa Pathway Hub (Spring/Fall USA)

A web portal that helps international students navigate the F-1 visa process. It brings together community-submitted visa experiences, interview preparation material, resources, testimonials, notices, and a blog in one React application.

## Features

- F-1 visa information and interview preparation guides
- Community visa experience sharing and browsing
- Testimonials and student stories
- Emergency notices and announcement banners
- Blog with searchable posts
- Resource directory and community links
- Student dashboard and profile pages
- Admin dashboard for managing notices, experiences, and testimonials
- Admin elections with candidate listings and voting
- Logo competition page

## Tech Stack

- **Framework:** React 18 + Vite 5 + TypeScript
- **Styling / UI:** Tailwind CSS, shadcn/ui (Radix UI), lucide-react
- **Routing / Data:** React Router, TanStack Query, React Hook Form + Zod
- **Backend:** Supabase (Auth, Postgres, Storage) and Firebase Firestore
- **Tooling:** ESLint, PostCSS, npm

## Getting Started

### Prerequisites

- Node.js 18+ and npm

### Setup

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create a local environment file from the example and fill in your own project values:

   ```bash
   cp .env.example .env
   ```

   Required variables:

   | Variable | Description |
   | --- | --- |
   | `VITE_SUPABASE_URL` | Supabase project URL |
   | `VITE_SUPABASE_ANON_KEY` | Supabase anon (public) key |
   | `VITE_FIREBASE_API_KEY` | Firebase web API key |
   | `VITE_FIREBASE_AUTH_DOMAIN` | Firebase auth domain |
   | `VITE_FIREBASE_PROJECT_ID` | Firebase project ID |
   | `VITE_FIREBASE_STORAGE_BUCKET` | Firebase storage bucket |
   | `VITE_FIREBASE_MESSAGING_SENDER_ID` | Firebase messaging sender ID |
   | `VITE_FIREBASE_APP_ID` | Firebase web app ID |

3. Start the development server:

   ```bash
   npm run dev
   ```

   The app runs at `http://localhost:8080`.

### Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Build for production |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

## Project Structure

```text
.
├── public/                     # Static assets
├── src/
│   ├── components/
│   │   ├── auth/               # AuthProvider and AdminAuthProvider
│   │   ├── home/               # Landing page sections
│   │   ├── layout/             # Header, Footer, layout pieces
│   │   ├── notice/             # Notice banner components
│   │   └── ui/                 # shadcn/ui components
│   ├── hooks/                  # Shared React hooks
│   ├── integrations/supabase/  # Supabase client and generated DB types
│   ├── lib/                    # Firebase/Supabase helpers and utilities
│   ├── pages/                  # Route-level pages
│   ├── server/middleware/      # Server-side helpers (rate limiting)
│   ├── types/                  # Shared TypeScript types
│   ├── utils/                  # Utilities
│   ├── App.tsx                 # Routes and providers
│   └── main.tsx                # Application entry point
├── supabase/                   # Supabase config and SQL migrations
├── .env.example                # Environment variable template
└── vite.config.ts              # Vite configuration
```

## Security Notes

- **Admin authentication:** Admin sign-in uses Supabase Auth (`signInWithPassword`) and verifies the user against the `admin_users` table. Admin-only tables and storage must be protected with Row Level Security (RLS) policies in Supabase; client-side route guards are not a security boundary. Do not rely on `sessionStorage` flags or any client-side credential comparison.
- **No secrets in `VITE_` variables:** Anything prefixed with `VITE_` is compiled into the browser bundle and is publicly visible. Only public client keys (Supabase anon key, Firebase web config) belong there. Never put a Supabase `service_role` key, admin password, JWT secret, or encryption key in a `VITE_` variable.
- **Credential rotation required:** Earlier versions of this repository contained a plaintext admin email/password and a hardcoded AES secret in source control. Those values remain in git history and must be treated as compromised. The owner must rotate the admin password and the AES key, and revoke/rotate any affected Supabase, Firebase, or other credentials.
- **Environment files:** `.env` and other local env files are gitignored. Commit only `.env.example` with empty placeholders.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

Copyright (c) 2026 Preshak Bhattarai
