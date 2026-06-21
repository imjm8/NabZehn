# NabZehn

AI-powered Persian knowledge platform. Evidence-based content delivered as short-form knowledge capsules.

## Status

Phase 0 — manual content creation via Telegram, Instagram, YouTube. No app or code yet.

## Repository Structure

```
nabzehn26/
├── product_req_doc.md              # Full PRD (personas, roadmap, monetization, architecture)
├── nabzehn_design_doc_v0.1.md      # Product vision, philosophy, learning model
├── content_design_doc.md           # Content types, schema, pipeline, confidence levels
├── content/
│   ├── README.md                   # Content guidelines
│   └── series/                     # Content capsules by series
└── AGENTS.md                       # AI agent instructions
```

## Planned Architecture

- **Frontend:** Next.js + Tailwind + TypeScript
- **Mobile:** React Native
- **Backend:** Node.js + PostgreSQL
- **Auth:** Clerk
- **AI:** OpenAI APIs
- **Vector DB:** Supabase pgvector
- **Hosting:** Vercel

## Content Model

- **Atomic unit:** Knowledge Capsule (30–120 sec read)
- **Framework:** Mechanism → Application → Context
- **Hierarchy:** Pillar → Domain → Topic → Series → Capsule
- **Confidence scale:** ★★★★★ to ★☆☆☆☆

## Key Principles

- All content must be evidence-based
- Never publish weak evidence (★★☆☆☆ or below)
- AI augments, never replaces thinking
- No clickbait, infinite feeds, or addiction loops
