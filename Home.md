# Memoriez Project Wiki

Welcome to the **Memoriez** project wiki for the Drake Glazers COMPSCI 732 group project.

Memoriez is a full-stack travel memory app that helps users capture memories at real-world locations, attach media, revisit past experiences on a map, share memories with friends, and organise saved places or memories into collections.

Use this wiki as the main reference point for project context, sprint notes, team responsibilities, technical documentation, and development practices.

---

## Quick Links

### Project
- [Home](Home)
- [References](References)

### Team
- [Team Roster](Team-Roster)
- [Roles & Responsibilities](Roles-&-Responsibilities)

### Meetings
- [Meeting Minutes Template](Meeting-Minutes-Template)
- [Meeting 04-04-2026 - Sprint Kickoff](Meetings-04-04-2026-Sprint-Kickoff)
- [Meeting 19-04-2026 - Sprint 1 Standup](Meetings-19-04-2026-Sprint-1-Standup)
- [Meeting 24-04-2026 - Sprint 1 Retro](Meetings-24-04-2026-Sprint-1-Retro)
- [Meeting 26-04-2026 - Sprint 2 Planning](Meetings-26-04-2026-Sprint-2-Planning)
- [Meeting 01-05-2026 - Sprint 2 Retro](Meetings-01-05-2026-Sprint-2-Retro)
- [Meeting 03-05-2026 - Sprint 3 Planning](Meetings-03-05-2026-Sprint-3-Planning)
- [Meeting 08-05-2026 - Sprint 3 Retro](Meetings-08-05-2026-Sprint-3-Retro)
- [Meeting 10-05-2026 - Sprint 4 Planning](Meetings-10-05-2026-Sprint-4-Planning)

### Technical Documentation
- [Application Pages](Application-Pages)
- [Database Schema](Database-Schema)
- [Git Etiquette](Git-Etiquette)

### Resources
  - [[System Architecture Overview]]
  - [[Clerk — Authentication]]
  - [[API Client — useApiClient]]
  - [[TanStack Query — Data Fetching]]
  - [[Media Upload & Management Flow]]
  - [[Memory Anniversary Notifications]]
---

## Project Summary

**Memoriez** is a location-based memory application built with an Expo React Native client and an Express/TypeScript backend.

The app allows users to:

- create memories tied to latitude and longitude coordinates
- upload photos and videos to memories
- view memories as pins on an interactive Mapbox map
- manage public, friends-only, and private memory visibility
- search for users and manage friends, requests, and blocked users
- save memories into named collections
- create travel lists or wishlists of places
- receive anniversary-style memory notifications

The main goal of the project is to provide a mobile-first experience for recording, revisiting, and sharing meaningful travel memories.

---

## Technical Overview

| Area | Technology |
|---|---|
| Client | React Native, Expo, Expo Router, NativeWind |
| Backend | Node.js, Express, TypeScript |
| Database | PostgreSQL with Prisma |
| Authentication | Clerk |
| Media Storage | Supabase Storage |
| Maps | Mapbox |
| Data Fetching | TanStack Query |
| State Management | Zustand |
| Testing | Vitest, Supertest |
| Deployment | Fly.io server deployment |

The repository is split into two main applications:

| Directory | Purpose |
|---|---|
| `client/` | Expo React Native app |
| `server/` | Express API, Prisma schema, tests, jobs, and deployment config |

---

## Core App Areas

| Area | Description |
|---|---|
| Memories | Create, edit, view, and delete location-based memories |
| Media | Attach images, videos, and other media to memories |
| Map | Display memories as interactive Mapbox pins |
| Explore | Discover public memories from other users |
| Friends | Search users, send requests, accept requests, remove friends, and block users |
| Saved Collections | Save public memories into personal collections |
| Lists | Create lists of places with notes and images |
| Profile | Manage display name, bio, avatar, and personal stats |
| Notifications | Store device tokens and support memory anniversary reminders |

---

## Meeting Documentation

All meetings should use the [Meeting Minutes Template](Meeting-Minutes-Template).

Each meeting page should record:

- date and time
- attendees
- meeting purpose
- sprint context
- discussion points
- decisions made
- action items
- blockers
- next steps

Meeting notes should be written clearly enough that a team member who missed the meeting can understand what changed and what they need to do next.

---

## Team Documentation

The team pages document who is working on the project and how responsibilities are divided.

Start here:

- [Team Roster](Team-Roster)
- [Roles & Responsibilities](Roles-&-Responsibilities)

Keep these pages updated when ownership changes, especially for backend routes, frontend screens, database work, testing, deployment, and documentation.

---

## Development Documentation

The technical pages should explain how the app is built and how contributors should work on it.

Important pages:

- [Application Pages](Application-Pages) — main screens, routes, and user flows
- [Database Schema](Database-Schema) — Prisma models, relationships, and important constraints
- [Git Etiquette](Git-Etiquette) — branch naming, commit style, pull requests, and merge expectations
- [References](References) — notes for complex features, APIs, third-party services, and implementation decisions