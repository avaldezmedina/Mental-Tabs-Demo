# Mental Tabs
### *unravel your mental tabs.*

> A calm, AI-powered journal and planner built for people who have too many thoughts open at once.

**Live at [mental-tab.vercel.app](https://mental-tab.vercel.app)**

![Next.js](https://img.shields.io/badge/Next.js_16-black?style=flat-square&logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-black?style=flat-square&logo=vercel)

---

## What Is This?

Mental Tabs is a productivity app built around one idea: your brain has too many tabs open, and you need somewhere to put them all before you can think clearly.

You open the app and type whatever is on your mind — tasks, ideas, random thoughts, reminders, links, things you don't want to forget. No structure required. That's the Brain Dump.

Then, optionally, you hit Unravel — and Claude (Anthropic's AI) reads through everything you just wrote and automatically organizes it into labeled folders called Tabs: school, work, home, personal, health, finances, ideas. It figures out what belongs where so you don't have to.

The rest of the app — a full calendar, habit tracker, focus timer, and personal dashboard — all connect back to those tabs. Everything in one place, organized the way your brain actually works.

---

## Features

### Brain Dump
The core of the app. Type anything without structure — tasks, voice memos, images, links, random thoughts. Every entry is saved in real time with session grouping, so items can always be traced back to the dump they came from. Long-press any card to edit, change type, star, or delete. Select multiple items for bulk actions.

### AI Unravel
One button sends all brain dump items to Claude via the Anthropic API. Claude reads the content and assigns each item to an existing tab or creates a new one. A three-stage animated overlay shows the process: analyzing, categorizing, results. Falls back to keyword-based sorting when no API key is present — the feature degrades gracefully rather than breaking. Gated behind a subscription tier, ready for payment integration.

### Mental Tabs
Tabs are life-category folders with three active states: Pinned (urgent, front of mind), Running (active background work), and Queued (on deck, not urgent). Tap any tab to open a full detail view — see all items, add new ones, check off tasks, or pull items in from the brain dump manually. Everything syncs in real time across devices.

### Calendar
Week view with day, month, and year toggles. Click any time slot to create an event. All-day events render in a dedicated row above the timed grid. Tap any event block to edit or delete. The sidebar shows pinned priorities and upcoming events calculated live. Events created here appear on the Dashboard's Today section automatically.

### Focus Mode
Select a tab to focus on, start a timer, and work. Sessions are logged to the database. Accumulated focus time surfaces on the You tab as a real stat. Ambient sound options included.

### You Tab
A personal dashboard with live stats: brain dumps this month, tabs created, tasks completed, and focus hours this week. Energy chart from daily self-reported check-ins. Current focus pulled from pinned tabs. Habits tracker with 7-day dot streaks. Wins log. Personal notes that save directly to your profile.

---

## Technical Architecture

### Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router, TypeScript) |
| Backend | Supabase (Postgres 15, Auth, Realtime, Storage) |
| AI | Anthropic Claude via `@anthropic-ai/sdk` |
| State | Zustand (5 domain stores) |
| Styling | Tailwind CSS + CSS custom properties |
| Deployment | Vercel |
| PWA | Native Next.js manifest + custom service worker |

### Data Model

The central design decision: brain dump entries and tab items share a single `items` table.

```
profiles
  └── tabs (pinned | running | queued | archived)
        └── items (tab_id = null means "still in brain dump")
brain_dump_sessions
  └── items (brain_dump_session_id preserved even after assignToTab())
calendar_events
habits + habit_logs
wins
energy_logs
focus_sessions
```

When an item moves from brain dump to a tab — manually or by AI — `tab_id` and `status` are updated but `brain_dump_session_id` is preserved. Every item can be traced back to the exact dump session it came from. The "FROM BRAIN DUMP" label in the UI is powered by this lineage.

### State Management

Five Zustand stores, one per domain:

```
useProfileStore   → authenticated user profile
useTabsStore      → tabs array + active category filter
useItemsStore     → itemsByTab (Record<tabId, Item[]>) + brainDumpItems
useCalendarStore  → events + view + selectedDate
useUIStore        → modal open states + active tab routing
```

Components never query Supabase directly. Every component reads from a store. Every hook writes to a store. This separation makes the React Native port straightforward — the hooks and store copy unchanged, only the JSX layer changes.

### Hook Architecture

```
src/hooks/
├── useTabs.ts           → CRUD + realtime subscription on tabs table
├── useItems.ts          → CRUD + assignToTab (lineage-preserving) + session creation
├── useCalendarEvents.ts → CRUD + realtime subscription on calendar_events table
├── useHabits.ts         → CRUD + logHabit/unlogHabit + streak calculation
├── useWins.ts           → CRUD for wins log
├── useStats.ts          → parallel COUNT queries for You tab stat cards
├── useFocusSessions.ts  → start/end sessions + weekly aggregate
└── useStorage.ts        → Supabase Storage upload/delete for file attachments
```

Each hook follows the same pattern: read `profile.id` from `useProfileStore`, fire a Supabase query, write the result to the Zustand store, set up a real-time subscription, and return action functions for components to call.

### AI Integration

`/api/unravel` is a Next.js API route that receives brain dump items and existing tabs from the client, builds a structured prompt, calls Claude requesting a JSON array of assignments, and returns `{ item_id, suggested_tab_id, suggested_tab_title, suggested_category, confidence, reasoning }` for each item. The API key is server-only. The route falls back to keyword matching if the key is not present.

### Security

- Row Level Security enabled on all 9 tables — users can only read and write their own data
- Supabase middleware refreshes the session on every request and redirects unauthenticated users
- `service_role` key never reaches the client
- `ANTHROPIC_API_KEY` is server-only, no `NEXT_PUBLIC_` prefix
- Postgres trigger auto-creates a profile row on signup — no orphaned auth users

### PWA

Network-first service worker caches the static shell on install and falls back to the cached root on offline navigation. API routes are skipped so Supabase failures are handled by the Zustand store — the app stays readable without a connection. An offline banner surfaces when `navigator.onLine` is false.

---

## Project Structure

```
src/
├── app/
│   ├── layout.tsx              # Root layout, font loading, PWA metadata
│   ├── page.tsx                # Entry point → AppShell
│   ├── globals.css             # CSS variables, brand tokens, animations
│   ├── manifest.ts             # PWA manifest
│   ├── auth/
│   │   ├── login/page.tsx      # Email/password + Google OAuth
│   │   └── callback/route.ts   # Supabase OAuth callback handler
│   └── api/
│       └── unravel/route.ts    # Claude API route (server-only)
├── components/
│   ├── layout/
│   │   ├── AppShell.tsx        # Tab router, loads profile on mount
│   │   ├── BottomNav.tsx       # Mobile bottom navigation
│   │   └── DesktopNav.tsx      # Desktop left sidebar navigation
│   ├── dashboard/DashboardTab.tsx
│   ├── calendar/CalendarTab.tsx
│   ├── dump/BrainDumpModal.tsx
│   ├── tabs/
│   │   ├── TabsTab.tsx
│   │   └── TabDetail.tsx       # Full-screen tab item view
│   ├── you/YouTab.tsx
│   └── focus/FocusMode.tsx
├── hooks/                      # All Supabase data access
├── store/index.ts              # 5 Zustand stores
├── types/index.ts              # TypeScript types mirroring DB schema
└── lib/
    ├── supabase/
    │   ├── client.ts           # Browser client
    │   └── server.ts           # Server client (RSC + API routes)
    └── utils.ts                # Shared utilities
supabase/
└── schema.sql                  # Full database schema
```

---

## License

MIT
