Memoriez is split into three independently deployed layers: a React Native mobile client, a Node.js REST API server, and a Supabase-hosted data backend (database + file storage). Clerk sits across all layers as the identity provider.

```
┌─────────────────────────────────────────────────────────────┐
│                        CLIENT                               │
│          React Native / Expo (iOS + Android)                │
│          Web build served via Vercel                        │
│                                                             │
│  ┌──────────────┐  ┌─────────────────┐  ┌───────────────┐   │
│  │ expo-router  │  │ TanStack Query  │  │    Zustand    │   │
│  │  (routing)   │  │ (server state)  │  │  (UI state)   │   │
│  └──────────────┘  └────────┬────────┘  └───────────────┘   │
│                             │                               │
│          useApiClient (fetch + JWT)                         │
└─────────────────────────────┼───────────────────────────────┘
                              │ HTTPS (EXPO_PUBLIC_API_URL)
                              ▼
┌────────────────────────────────────────────────────────────┐
│                        SERVER                              │
│         Node.js + Express — deployed on Fly.io (syd)       │
│                                                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │ Clerk JWT    │  │     Zod      │  │   Prisma ORM     │  │
│  │ middleware   │  │  validation  │  │ (query builder)  │  │
│  └──────────────┘  └──────────────┘  └────────┬─────────┘  │
└───────────────────────────────────────────────┼────────────┘
                                                │
                    ┌───────────────────────────┴───────────┐
                    ▼                                       ▼
┌───────────────────────────┐   ┌─────────────────────────────┐
│       SUPABASE DB         │   │      SUPABASE STORAGE       │
│   PostgreSQL (managed)    │   │   Object storage (S3-like)  │
│                           │   │                             │
│  Users, Memories, Media,  │   │  Photos, videos, avatars    │
│  Lists, Friends, Saved,   │   │  Accessed via signed URLs   │
│  DeviceTokens             │   │  (time-limited, per-file)   │
└───────────────────────────┘   └─────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                    CLERK (Identity)                         │
│  Issues JWTs consumed by both client and server.            │
│  Client: ClerkProvider + useAuth()                          │
│  Server: verifyToken() in requireApiAuth middleware         │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│               GITHUB ACTIONS (Background Jobs)              │
│  Anniversary notification job runs hourly via cron,         │
│  queries DeviceTokens + Memories, sends Expo push           │
└─────────────────────────────────────────────────────────────┘
```

### Layer responsibilities

| Layer | Technology | Hosted on |
|---|---|---|
| Mobile client | React Native + Expo | EAS (iOS/Android), Vercel (web) |
| REST API | Node.js + Express | Fly.io (Sydney) |
| Database | PostgreSQL via Prisma | Supabase |
| File storage | Supabase Storage | Supabase |
| Auth | Clerk | Clerk (managed) |
| Background jobs | GitHub Actions cron | GitHub |
| Maps | Mapbox (client-side SDK) | CDN |

### Key data flows

**Reading a memory**
1. Client calls `api.get('/api/memories/:id')` with a Clerk JWT in the `Authorization` header.
2. Server middleware verifies the JWT with Clerk, then Prisma queries PostgreSQL for the memory row and its associated media paths.
3. Server calls Supabase Storage to generate signed URLs for each media file (valid for 1 hour) and returns everything to the client in one response.
4. TanStack Query caches the result — subsequent views of the same memory are served from cache until invalidated.

**Uploading media**
1. Client posts to `/api/media/upload-url` to get a signed upload URL from the server.
2. Server generates the URL via the Supabase service role key (never exposed to the client) and returns it.
3. Client PUTs the file bytes directly to Supabase Storage using the signed URL — the file never passes through the Express server.
4. Client posts the resulting storage path to `/api/memories/:id/media` to persist the reference in PostgreSQL.

**Authentication**
- Clerk issues a short-lived JWT on every sign-in.
- The client attaches it to every API request via `useApiClient`.
- The server's `requireApiAuth` middleware verifies the token with Clerk's public key on every request — no session is stored server-side.
