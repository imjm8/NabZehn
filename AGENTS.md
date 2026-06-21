# AGENTS.md — NabZehn Repository

## What This Is

Documentation-only repository for **NabZehn**, an AI-powered Persian knowledge platform. No code yet — currently in planning/design phase (Phase 0).

## Key Documents

| File | Purpose |
|------|---------|
| `product_req_doc.md` | Full PRD: personas, roadmap, monetization, technical architecture |
| `nabzehn_design_doc_v0.1.md` | Product vision, philosophy, learning model, phased evolution |
| `content_design_doc.md` | Content types, schema, pipeline, scientific confidence levels |

## Architecture (Planned)

- **Frontend:** Next.js + Tailwind + TypeScript
- **Mobile:** React Native
- **Backend:** Node.js + PostgreSQL
- **Auth:** Clerk
- **AI:** OpenAI APIs
- **Vector DB:** Supabase pgvector
- **CMS:** Notion or Payload
- **Hosting:** Vercel

## Content Model

- **Atomic unit:** Knowledge Capsule (30–120 sec read)
- **Framework:** Mechanism → Application → Context
- **Hierarchy:** Pillar → Domain → Topic → Series → Capsule
- **Confidence scale:** ★★★★★ (strong consensus) to ★☆☆☆☆ (pseudoscience — reject)

## Current Phase

Phase 0: Manual content creation via Telegram, Instagram, YouTube. No app, no AI, no code.

## Conventions

- All content must be evidence-based (scientific papers, books, expert sources)
- Never publish pseudoscience or weak evidence (★★☆☆☆ or below)
- AI mentor augments wisdom, never replaces thinking or acts as authority
- Avoid: clickbait, infinite feeds, addiction loops, fear-based content
