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
