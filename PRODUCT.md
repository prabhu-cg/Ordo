# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

React, TypeScript, Vite, Tailwind CSS, shadcn/ui, Lucide, Zustand, Dexie/IndexedDB, Zod, dnd-kit, Vitest, Playwright; deploy target Vercel. Specified by the user in the master brief.

## Users

Lead audience: solo founders and independent makers planning one product at a time. Also freelancers/consultants, startup founders, small product teams and product managers.

## Product Purpose

Ordo is a lightweight, browser-first product roadmap builder: visual roadmap creation, basic strategy planning (objectives, initiatives, features), lightweight prioritisation, and roadmap communication/export. Success: a solo founder can go from blank to a shareable roadmap without registering or learning a methodology.

## Positioning

Local-first and account-free: the roadmap lives in the user's browser (IndexedDB), with backup/restore under the user's control. No mandatory registration and no AI dependency in V1.

## Operating Context

Desktop-first browser app, used in focused planning sessions. One dataset (product, objectives, initiatives, features, milestones) rendered through multiple views.

A visitor on the public site sees "Get started" until their browser holds a product, then "Open Ordo". Cancelling product creation always lands them in the tool, never back on the marketing page.

## Capabilities and Constraints

- Versioned data schema with migrations; soft deletion; backup and restore.
- No external database or authentication in V1; free-first infrastructure.
- No hardcoded demonstration data in production.
- Shipped through Phase 5: planning workspace (objectives, initiatives, features), roadmaps in three views (now/next/later, timeline, board) with drag and drop, undo and dependencies, prioritisation matrix, templates, export (PNG, PDF/print, CSV, JSON), import/restore, appearance settings and data management.
- Static site with a strict CSP; no secrets, no server. Analytics are off unless explicitly configured, and never receive product or roadmap content.

## Brand Commitments

- Name: Ordo.
- Tagline: "Plan better. Build smarter".
- Visual tokens follow the Doxa system (github.com/prabhu-cg/Doxa) as specified by the user; the shipped system is recorded in `DESIGN.md` and `docs/DESIGN_SYSTEM.md`.
- Logo: the supplied ring-and-amber-swoosh mark (`public/ordo-logo.svg`) alongside the wordmark.

## Evidence on Hand

None: no customers, testimonials, metrics or sample data exist. Do not fabricate any.

## Product Principles

1. Simple before sophisticated.
2. Strategy without unnecessary complexity; progressive disclosure.
3. One dataset, multiple visualisations.
4. Local-first data ownership; never lose the user's work.
5. Every control works; no fake buttons.

## Accessibility & Inclusion

Keyboard accessibility and accessible forms/controls required; WCAG AA contrast.
