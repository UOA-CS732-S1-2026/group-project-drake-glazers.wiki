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