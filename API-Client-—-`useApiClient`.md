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