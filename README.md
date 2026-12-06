# HIKMAH STUDIO

**Your Imagination. Brought to Life.**

HIKMAH STUDIO is an AI-powered creative platform under HIKMAH LABS.

Its mission is to help people transform photographs and creative ideas into high-quality videos using AI.

## Product Vision

Build a professional, accessible and commercially sustainable AI video creation platform.

### Core Features

- Image-to-video generation
- Text-guided video creation
- Creative styles and visual controls
- Video previews and downloads
- User accounts and personal libraries
- Credit-based generation
- Subscription and payment management
- Generation history and job tracking

### Future Capabilities

- Talking photographs
- Lip synchronization
- AI presenters
- Multilingual narration
- Cinematic and promotional video creation

## Technical Direction

- Frontend: React, TypeScript and Vite
- Backend: Node.js, TypeScript and Express
- Database: MongoDB Atlas
- Media storage: Cloudflare R2
- AI generation: Provider-independent API adapters
- Initial AI provider candidate: fal.ai
- Frontend hosting: Vercel or an approved commercial alternative
- Backend and workers: Render or an approved commercial alternative
- Payments: Paystack, with M-PESA integration planned

Final provider selection, pricing, licensing and commercial access must be verified before implementation.

## Architecture Principles

1. Keep AI providers interchangeable.
2. Use asynchronous generation jobs.
3. Track generation costs and credit usage.
4. Protect user uploads and generated media.
5. Keep API keys and secrets server-side.
6. Verify payment webhooks.
7. Prevent duplicate charges and credit deductions.
8. Design for reliability and future scaling.

## Development Rules

- GitHub is the source of truth.
- Use a live-first development workflow.
- No unnecessary local builds or tests.
- Deploy controlled changes and verify live behavior.
- Protect existing working functionality.
- Never invent API capabilities, prices or provider licensing.
- Label features as implemented, unverified or planned.
- Do not promise unlimited AI generation.

## Commercial Principles

HIKMAH STUDIO will use transparent credit-based generation and clearly defined subscription plans.

Subscription prices must be based on verified AI generation costs, storage, infrastructure, payment fees and sustainable margins.

## Security and Responsible Use

- Require appropriate rights and consent for uploaded photographs.
- Prevent impersonation and deceptive misuse.
- Validate uploaded files.
- Enforce user authorization and rate limits.
- Protect personal information.
- Provide appropriate privacy, retention and deletion controls.

## Project Status

**Current phase:** Phase 1 — Foundation

**Current state:** GitHub repository connected; initial project documentation being established.

No production application, payment system or AI generation pipeline is claimed to be implemented yet.

---

HIKMAH LABS