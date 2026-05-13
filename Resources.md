## System Architecture Overview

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


## Clerk — Authentication

Clerk handles user sign-in, sign-up, and session management. It is configured in `app/_layout.tsx`.

### How it works

`ClerkProvider` wraps the entire app and provides auth context to every screen. It needs two things:

- `publishableKey` — your Clerk project's public key, stored in `.env` as `EXPO_PUBLIC_CLERK_PUBLISHABLE_KEY`
- `tokenCache` — tells Clerk to store the session token securely on the device using iOS/Android secure storage

### Auth redirect

The root layout automatically redirects unauthenticated users to the sign-in screen:

```tsx
const { isSignedIn, isLoaded } = useAuth();

useEffect(() => {
  if (!isLoaded) return;
  SplashScreen.hideAsync();
  if (!isSignedIn) {
    router.replace('/(auth)/sign-in');
  }
}, [isLoaded, isSignedIn]);
```

- `isLoaded` — false while Clerk is still initialising. The splash screen stays visible and the app renders nothing until this is true.
- `isSignedIn` — once loaded, if false the user is sent to `/(auth)/sign-in` using `replace` so they cannot press back to bypass it.

### Auth screens

Sign-in and sign-up screens live in `app/(auth)/`. This route group has no tab bar, so auth screens display full screen.

### Useful Clerk hooks

```tsx
import { useAuth, useUser } from '@clerk/clerk-expo';

const { isSignedIn, signOut } = useAuth();
const { user } = useUser(); // user.id, user.emailAddresses, etc.
```

---

## API Client — `useApiClient`

Located at `app/lib/api.ts`. A custom hook that wraps `fetch` and automatically attaches the signed-in user's JWT to every request.

### Why a hook

Clerk's `getToken()` must be called inside a React component or hook. This means the API client must also be a hook — you cannot use it at module level.

### Usage

```tsx
import { useApiClient } from '@/app/lib/api';

export default function MyScreen() {
  const api = useApiClient();

  const fetchMemories = async () => {
    const data = await api.get('/memories');
  };

  const createMemory = async () => {
    await api.post('/memories', { title: 'Trip to Japan' });
  };

  const updateMemory = async (id: string) => {
    await api.put(`/memories/${id}`, { title: 'Updated title' });
  };

  const deleteMemory = async (id: string) => {
    await api.delete(`/memories/${id}`);
  };
}
```

### Available methods

| Method | Usage |
|--------|-------|
| `api.get(path)` | Fetch data |
| `api.post(path, body)` | Create a new resource |
| `api.put(path, body)` | Update an existing resource |
| `api.delete(path)` | Delete a resource |

### Environment variable

The base URL is set in `.env`:

```
EXPO_PUBLIC_API_URL=http://localhost:3000
```

If not set, it falls back to `http://localhost:3000`.

### Error handling

Any non-2xx response throws an error with the status code and message. Wrap calls in `try/catch` or let TanStack Query handle it.

---

## TanStack Query — Data Fetching

TanStack Query manages server state — fetching, caching, and refetching data. The `QueryClient` is set up in `app/_layout.tsx` and wraps the entire app.

### Usage with the API client

Combine `useApiClient` with `useQuery` for fetching and `useMutation` for creating/updating/deleting:

```tsx
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { useApiClient } from '@/app/lib/api';

export default function MemoriesScreen() {
  const api = useApiClient();
  const queryClient = useQueryClient();

  // Fetch all memories
  const { data, isLoading, isError } = useQuery({
    queryKey: ['memories'],
    queryFn: () => api.get('/memories'),
  });

  // Create a new memory
  const { mutate: createMemory } = useMutation({
    mutationFn: (body: { title: string }) => api.post('/memories', body),
    onSuccess: () => {
      // Refetch the memories list after creating one
      queryClient.invalidateQueries({ queryKey: ['memories'] });
    },
  });

  if (isLoading) return <Text>Loading...</Text>;
  if (isError) return <Text>Something went wrong</Text>;

  return (
    <>
      {data.map((memory: any) => <Text key={memory.id}>{memory.title}</Text>)}
      <Button onPress={() => createMemory({ title: 'New memory' })} title="Add" />
    </>
  );
}
```

### Key concepts

**`queryKey`** — a unique identifier for a query. TanStack Query uses this to cache and invalidate data. Use arrays and include any IDs the query depends on:

```tsx
queryKey: ['memories']           // all memories
queryKey: ['memories', id]       // a single memory by ID
queryKey: ['friends']            // all friends
```

**`invalidateQueries`** — tells TanStack Query that cached data is stale and should be refetched. Call this after a mutation succeeds.

**`isLoading` / `isError`** — use these to show loading and error states instead of managing that state yourself.

### Fetching a single item

```tsx
const { data: memory } = useQuery({
  queryKey: ['memories', id],
  queryFn: () => api.get(`/memories/${id}`),
});
```

## Media Upload & Management Flow

### Upload Flow

    POST /api/media/upload-url
    { mediaType, fileExt }
            │
            ▼
    Validate mediaType + extension combo
    Generate path: memories/{userId}/{uuid}.{ext}
            │
            ▼
    createSignedUploadUrl()
            │
            ▼
    Return { signedUrl, token, path } to client
            │
            ▼
    Client: PUT signedUrl (file bytes) ──────────────► Supabase Storage
                                                       - Enforce 50MB limit
                                                       - Enforce MIME types
                                                            │
                                                            ▼
                                                          200 OK

---

### Attach Media to a Memory

    POST /api/memories/:memoryId/media
    { mediaPath, mediaType }
            │
            ▼
    Check memory ownership (memory.userId == req.authUserId)
            │
            ▼
    INSERT Media row { memoryId, mediaPath, mediaType }
            │
            ▼
    201 { media row }

---

### Read Media

    GET /api/memories/:memoryId/media
            │
            ▼
    Check memory ownership
    Fetch Media rows from DB
            │
            ▼
    createSignedUrls(paths, 3600s) ──► Supabase Storage
                                             │
                                             ▼
                                  [{ path, signedUrl }]
            │
            ▼
    200 [{ ...media, signedUrl }]

---

### Delete a Single Media Item

    DELETE /api/media/:id
            │
            ▼
    Check ownership via media.memory.userId
            │
            ▼
    storage.remove(path) ──► Supabase Storage (delete object)
            │
            ▼
    DELETE Media row from DB
            │
            ▼
    200 { id }

---

### Delete a Memory (Cascade)

    DELETE /api/memories/:id
            │
            ▼
    Fetch all media paths for this memory
            │
            ▼
    DELETE Memory row
    (Prisma cascade deletes all Media rows)
            │
            ▼
    storage.remove(all paths) ──► Supabase Storage (delete all objects)
            │
            ▼
    200 { memory }

---
## Memory Anniversary Notifications

**Purpose**  
Send a push notification when a memory's month/day matches today and the memory was created in a prior year.

### Key files and routes

- `client/lib/notifications.ts` - Registers the device, gets the Expo token, and posts to `POST /api/device-tokens`.
- `client/app/_layout.tsx` - Triggers registration after sign-in and handles notification taps.
- `client/app/memory/[id]/index.tsx` - Memory detail screen for `/memory/:id`.
- `server/src/routes/deviceTokens.ts` - Handles `POST /device-tokens` (mounted under `/api` in `server/src/index.ts`) and upserts the device token + timeZone.
- `server/src/jobs/anniversaryNotifications.ts` - Fetches tokens + memories, filters by date/time zone, sends Expo pushes, and removes invalid tokens.
- `.github/workflows/anniversary-notifications.yml` - Cron schedule that runs the job via `npx tsx src/jobs/anniversaryNotifications.ts`.

### How it works

**1) Device registration (client)**
- On sign-in, the app requests notification permission and registers the device (`client/app/_layout.tsx`).
- `client/lib/notifications.ts` collects `token`, `platform`, and device `timeZone` and posts to `POST /api/device-tokens`.
- The server route lives in `server/src/routes/deviceTokens.ts` and is mounted under `/api` in `server/src/index.ts`.

**2) Scheduled job (server)**
- A GitHub Action runs every hour and executes `server/src/jobs/anniversaryNotifications.ts`.
- The workflow is defined in `.github/workflows/anniversary-notifications.yml`.
- `ANNIVERSARY_NOTIFICATION_HOUR` (default 9) controls the local hour when notifications should be sent.

**3) Time-zone aware filtering**
- Device tokens are grouped by `timeZone`.
- For each time zone, the job checks if the current local hour equals `ANNIVERSARY_NOTIFICATION_HOUR`.
- It queries the `Memory` table (Prisma) for items where `createdAt` month/day match today.
- A memory qualifies only if its year is less than the current year.

**4) Notification payload**
- For each qualifying memory and device token, it sends an Expo push payload:
  - `title`: Memory Anniversary
  - `body`: "X years ago - \"<memory title>\""
  - `data`: `{ memoryId }`

**5) Tap handling**
- `client/app/_layout.tsx` listens for notification taps and calls `router.push(`/memory/${memoryId}`)`.
- The target screen is `client/app/memory/[id]/index.tsx` (route `/memory/:id`).

**6) Token cleanup**
- If Expo returns `DeviceNotRegistered`, the token is deleted from the database to avoid repeated failures (job file handles cleanup).

### Summary flow 

Register device + timezone -> hourly job checks local hour -> filter memories by month/day + prior year -> send push -> tap opens memory -> invalid tokens removed.
