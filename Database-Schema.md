# Database Schema

## Users

Synced with Clerk via webhooks. Clerk provides the primary key.

| Column | Type | Notes |
|--------|------|-------|
| id | string (PK) | From Clerk |
| email | string | Unique |
| created_at | timestamp | |
| updated_at | timestamp | |

## User Profiles

Separated from Users to keep public-facing info distinct.

| Column | Type | Notes |
|--------|------|-------|
| id | uuid (PK) | |
| user_id | string (FK → Users) | Unique |
| display_name | string | |
| bio | text | Nullable |
| avatar_url | string | Nullable |

## Memories

| Column | Type | Notes |
|--------|------|-------|
| id | uuid (PK) | |
| user_id | string (FK → Users) | |
| title | string | |
| latitude | float | |
| longitude | float | |
| visibility | enum | `public` / `private` |
| created_at | timestamp | |
| updated_at | timestamp | |

## Memory Items

Each memory can have multiple sub-items (text, photos, videos, voice notes).

| Column | Type | Notes |
|--------|------|-------|
| id | uuid (PK) | |
| memory_id | uuid (FK → Memories, cascade delete) | |
| title | string | |
| description | text | Nullable |
| media_type | enum | `image` / `video` / `voice_note` |
| media_url | string | Nullable |
| sort_order | int | For ordering within a memory |
| created_at | timestamp | |

## Media

Stores uploaded media files linked to a memory via Supabase Storage paths.

| Column | Type | Notes |
|--------|------|-------|
| id | uuid (PK) | |
| memory_id | uuid (FK → Memories, cascade delete) | |
| media_path | string | Supabase Storage path |
| media_type | enum | `image` / `video` / `voice_note` |
| created_at | timestamp | |
| updated_at | timestamp | |

## Friend Requests

| Column | Type | Notes |
|--------|------|-------|
| id | uuid (PK) | |
| from_user_id | string (FK → Users) | |
| to_user_id | string (FK → Users) | |
| status | enum | `pending` / `accepted` / `rejected` |
| created_at | timestamp | |
| updated_at | timestamp | |

## Lists

| Column | Type | Notes |
|--------|------|-------|
| id | uuid (PK) | |
| user_id | string (FK → Users) | |
| name | string | |
| description | text | Nullable |
| created_at | timestamp | |

## List Items

| Column | Type | Notes |
|--------|------|-------|
| id | uuid (PK) | |
| list_id | uuid (FK → Lists) | |
| latitude | float | |
| longitude | float | |
| notes | text | Nullable |
| created_at | timestamp | |

## Relationships

    Users 1──* Memories
    Users 1──1 User Profiles
    Users 1──* Friend Requests (as sender)
    Users 1──* Friend Requests (as receiver)
    Users 1──* Lists
    Memories 1──* Memory Items (cascade delete)
    Memories 1──* Media (cascade delete)
    Lists 1──* List Items