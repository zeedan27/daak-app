---
trigger: glob
globs: "apps/web/src/**/*.tsx, apps/mobile/src/**/*.tsx, apps/mobile/App.tsx"
description: Visual standards, accessibility, and DESIGN.md token adherence for Daak v2 UI components.
---

# UI Component Standards (Daak v2)
- Web (`apps/web`) colors, surfaces, borders and type come from the CSS variables in `apps/web/src/app/globals.css` (teal-on-paper light, green-black-bone dark). Mobile (`apps/mobile`) colors come from `MOBILE_PALETTE` in `apps/mobile/src/citizenCore.ts`. `DESIGN.md` still describes the earlier web look. Never introduce unvetted hardcoded hexes or neon dark-mode gradients.
- Keep the emergency color (`--sos` on web, Emergency Crimson on mobile) strictly semantic (SOS, countdown cancel, active distress, SLA breach `>10m`) — never decorative.
- Prevent generic template patterns: no ALL-CAPS tracked eyebrows above headings, no uniform shadow-heavy SaaS card grids, no decorative page-load stagger animations.
- Web (`apps/web`): `Funnel Display` + `Funnel Sans`, with `DM Mono` for coordinates, case IDs and `MM:SS` timers only, with `tabular-nums`; visible `:focus-visible` outlines, keyboard navigation, semantic landmarks, and explicit `<label>` elements.
- Mobile (`apps/mobile`): Native OS typography (`Roboto` Material 3 / `SF Pro` HIG), minimum `48x48 dp` / `44x44 pt` touch targets with `>= 8 dp` spacing, edge-to-edge safe areas, and `prefers-reduced-motion` support.
- Every view and panel must implement all 5 UI states: Loading (skeletons), Empty (actionable), Success, Partial Error, and Fatal Error.
