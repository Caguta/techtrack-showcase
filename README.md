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

## Product screenshots

All screenshots use fictional demonstration data.

### Scheduling and shift coverage

<p align="center">
<img src="1-admin-calendar-desktop-light.png" width="900" alt="Administrator scheduling calendar">
</p>

### Crew requirements and booking offers

<p align="center">
<img src="6-job-crew-requirements-desktop.png" width="900" alt="Qualification requirements">
</p>

<p align="center">
<img src="2-choose-people-send-offers-desktop.png" width="900" alt="Review draft crew offers">
</p>

### Worker experience

<p align="center">
<img src="5-worker-home-phone-dark.png" width="260" alt="Worker dashboard">
<img src="4-worker-offer-phone-light.png" width="260" alt="Shift offer">
</p>

### Email notifications

<p align="center">
<img src="3-offer-email-phone.png" width="420" alt="Example shift offer email">
</p>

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
