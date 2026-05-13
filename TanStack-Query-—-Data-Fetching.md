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