# TechTrack

**Modular workforce scheduling and crew management.**

[Developer profile](https://github.com/Caguta) · [Brope Access Solutions](https://brope.co.uk)

## The problem

Businesses that staff shifts need to coordinate workers, bookings, qualifications and job requirements. Different industries have different terminology and operational needs, making generic scheduling tools difficult to adapt.

TechTrack is being developed around a shared workforce management core with industry-specific extensions, starting with rope access and confined space operations.

## Product direction

- Multi-job and multi-shift crew scheduling
- Worker and administrator workflows
- Industry-specific qualification and job requirement configurations
- Modular trade packs that adapt terminology and rules without duplicating the core platform

## Engineering approach

| Area | Technology |
| --- | --- |
| Frontend | React, TypeScript, Vite, Tailwind CSS, TanStack Query |
| API | Hono, Cloudflare Workers |
| Data | Cloudflare D1, Drizzle ORM |
| Validation | Zod |
| Testing | Vitest, Playwright |
| Tooling | pnpm monorepo |

The architecture separates the web application, API, shared types, data layer and industry extensions. Automated checks and browser tests support maintainability and iterative development.

## Development status

TechTrack is in development. The capabilities above describe the product direction rather than a claim that every feature is production-ready.

## About the builder

Developed by Brope Access Solutions Ltd, combining industrial experience with practical software engineering.

---

This repository is a public product and engineering showcase. The application source code is maintained privately.
