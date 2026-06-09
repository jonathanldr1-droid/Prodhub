# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**TLC Prod Hub** — a production management dashboard for The Life Church's audio/visual team. Built as a React SPA with Supabase as the backend and Google Sheets as an external data source for microphone assignments.

## Commands

```bash
npm run dev       # Start Vite dev server
npm run build     # Production build
npm run preview   # Preview production build locally
```

No test runner or linter is configured.

## Architecture

The entire application lives in a **single file**: `src/App.jsx` (~1400+ lines). There are no separate component files — every component, hook, and utility is defined inline.

### Data Layer

A custom REST client (`sb`) wraps Supabase's PostgREST API directly via `fetch`. It does **not** use the Supabase JS SDK. Four tables are used:

| Table | Purpose |
|---|---|
| `tlc_schedule` | Upcoming service schedule entries |
| `tlc_rundown` | Recurring Sunday production timeline |
| `tlc_links` | Resource/gear documentation links |
| `tlc_chat` | Team chat messages |

All tables use a `sort_order` column for display ordering. Helper functions (`dbToSchedule`, `dbToRundown`, `dbToLinks`, `dbToMsg`, `toDbRows`) handle serialization between DB rows and app state.

On mount, `useSupabase()` loads all four tables and overrides the built-in `DEFAULT_*` constants. The app functions fully offline using those defaults.

### Styling

All styles are **inline JavaScript objects** — no CSS files, no CSS modules, no Tailwind. Shared style constants live in the `S` object near the top of `App.jsx`. Color tokens (`GOLD`, `GOLD_LT`, `BG`, etc.) are defined as module-level constants. Responsive sizing uses CSS `clamp()` expressions inside inline style strings.

### Custom Event Bus

Tab navigation and drawer state use `CustomEvent` dispatched on `document` to avoid prop drilling:

```js
document.dispatchEvent(new CustomEvent("switchTab", { detail: "audio" }))
document.dispatchEvent(new CustomEvent("closeAdmin"))
```

Components listen for these in `useEffect` with `addEventListener`.

### Google Sheets Sync (`useSheetSync`)

Fetches a published Google Sheets CSV. Because of CORS, it tries **four proxy services in sequence** (corsproxy.io → allorigins.win → thingproxy.freeboard.io → …) with an 8–10s timeout each. The CSV parser is RFC-4180 compliant (handles quoted commas). Users can also paste CSV text manually.

### Chat (`useChatSubscription`)

Uses **polling** (4-second interval) against `tlc_chat`, not Supabase Realtime WebSockets. Messages are **optimistically inserted** with a temp ID (`opt_${Date.now()}`), then replaced by the DB-assigned ID on the next poll. The username is persisted to `localStorage`.

### Admin Access

The admin drawer is protected by a 4-digit PIN modal (`PinModal`). The PIN is hardcoded client-side — it is intentional security-theater for casual access control only, not real security.

### Credentials

Supabase URL and anon key are hardcoded in `App.jsx` (lines ~19–20). This is intentional — it's a public anon key relying on Supabase Row-Level Security policies. Do not move them to environment variables unless also updating the build/deploy pipeline.

## Key Conventions

- **Do not split `App.jsx` into multiple files** without understanding that all state, helpers, and components are tightly coupled. A full refactor would be needed.
- When adding a new Supabase table, add a corresponding `DEFAULT_*` constant, a `dbTo*()` deserializer, and load it inside `useSupabase()`.
- New admin-editable sections should be added to `AdminDrawer` and follow the same save pattern: `sb.replace(table, toDbRows(items))`.
- Tab IDs (`"dashboard"`, `"audio"`, `"schedule"`, `"chat"`, `"links"`) are used across the `switchTab` custom event and the `activeTab` state — keep them consistent if adding tabs.
