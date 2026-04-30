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
