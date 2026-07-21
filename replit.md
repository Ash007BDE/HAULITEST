# HALI Investor Demo

Platform name: **HALI** (haliwomen.com)
A WhatsApp-native women's health platform prototype for Nairobi professional women (35–55). Built as a clickable investor demo showcasing the full operational coordination layer behind a WhatsApp-first care journey.

## Run & Operate

- `pnpm --filter @workspace/hali-health run dev` — run the frontend (port 18132)
- `pnpm --filter @workspace/api-server run dev` — run the API server (port 5000, unused by demo)
- `pnpm run typecheck` — full typecheck across all packages

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite + Tailwind CSS + framer-motion + sonner toasts
- Routing: wouter
- No backend — all mock data

## Where things live

- `artifacts/hali-health/src/pages/dashboard.tsx` — Phase 1 split-screen (WhatsApp phone + coordinator view)
- `artifacts/hali-health/src/pages/ops-dashboard.tsx` — Full 12-section ops dashboard
- `artifacts/hali-health/src/components/` — coordinator-view, whatsapp-phone, top-nav
- `artifacts/hali-health/src/App.tsx` — routes: `/` (Phase 1), `/ops` (Ops Dashboard)
- `artifacts/hali-health/src/index.css` — HALI brand theme (CSS variables)

## Product

Two views:

### Phase 1 — Split-screen Demo (`/`)
Left: WhatsApp phone mockup (Amina W.'s full conversation). Right: Coordinator view — client card, clinical snapshot, 10-stage journey tracker, action buttons, message templates.

### Ops Dashboard (`/ops`) — 12 sections:
1. **Command Centre** — 10-metric grid + clickable priority queue
2. **Triage Queue** — 5-client triage cards with risk scoring
3. **Client Profiles** — Amina W. full profile (vitals, labs, timeline, notes)
4. **Clinician Review** — Queue + review panel with approval actions
5. **WhatsApp Messages** — Live conversation list + thread view + compose with template shortcuts
6. **Bookings** — Calendar table with reminder/confirm actions
7. **Test Kits** — Lab order tracker (AfyaLab, Lancet) with status pipeline
8. **Reports** — Clinical report list + detail view with approval workflow
9. **Care Plans** — Plan builder with checkbox components + approval gate
10. **Follow-ups** — Due today, upcoming, missed, renewals
11. **Workflow Simulator** — Step-by-step Amina W. journey (17 steps, mark-complete interactive)
12. **Admin & Permissions** — Role cards (Coordinator/Clinician/Nutritionist/Admin) + audit log

## Architecture decisions

- Single-file ops dashboard (`ops-dashboard.tsx`) for demo simplicity — all mock data as module-level constants
- All section switching is `useState` only (no router tabs) for instant transitions
- framer-motion `AnimatePresence` on section change for smooth UX
- `sonner` toasts on all interactive buttons so every click gives feedback
- Safety gates: care plan "Send" button disabled until approved; reports require clinician approval badge

## User preferences

- HALI brand: cream bg (`hsl(40 30% 96%)`), deep green primary (`hsl(152 54% 18%)`), terracotta accent (`hsl(22 52% 55%)`)
- Fonts: DM Serif Display (headings), Inter (body)
- No backend — all mock data, fully self-contained prototype

## Gotchas

- The "Message Templates" section (old section 9) is superseded by "WhatsApp Messages" — the code block exists but nav item was removed; it won't render unless nav is restored
- `WA_THREAD` is typed as `Record<string, ...>` — when sending a new message from the compose box, it appends to the local state copy only (resets on page reload by design for demo)
- Simulator steps use local state clone of `WORKFLOW_STEPS` — "Reset" button restores from the constant

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
