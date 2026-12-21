# TerraTales — The Living Earth

**TerraTales** is a production-ready, multilingual, scientific Earth exploration, satellite atlas, narrated storytelling, and progressive mastery platform built with **Next.js 16 (App Router)**, **TypeScript**, **Three.js**, **Leaflet**, **Prisma ORM (SQLite / PostgreSQL-ready)**, **Tailwind CSS**, **Vitest**, and **Playwright**.

---

## Core Capabilities

1. **Cinematic 3D Earth Arrival Intro**
   - Non-blocking WebGL Three.js 3D globe approaching from orbital space with NASA Blue Marble & cloud textures, reduced-motion accessibility support (`prefers-reduced-motion`), `Skip Intro`, session/local memory, and header replay button.
2. **Interactive Earth Atlas (`/atlas` & `/atlas/[slug]`)**
   - Dual **3D Orbital Globe** (Day/Night VIIRS Black Marble toggle, drag rotation, zoom, 3D location beacons) and **2D Spectral Satellite Map**.
   - **15 Verified NASA GIBS WMTS & WMS Scientific Layers**: True Color, Natural Color, Infrared (8.5–11 µm), Thermal Infrared (10.8 µm), Brightness Temperature (Band I5), False Color (SWIR-NIR-Red), Vegetation (NDVI), Land Surface Temperature, Ocean Sea Surface Temperature (GHRSST MUR), Cloud Coverage, Active Fires (VIIRS 375m WMS), Floods (VIIRS/MODIS 2-Day), Atmospheric Aerosol Optical Depth, Nighttime Lights, and Topographic & Terrain (ASTER GDEM).
   - **Historical Time Control & Draggable Split Comparison Slider**: Date selector (`2000-02-24` to near-real-time with automatic pre-2018 MODIS Terra fallback), `-1 Yr` / `-1 Day` / `+1 Day` / `+1 Yr`, animated time-series playback, and a draggable Before/After comparison handle.
3. **Live Earth Observatory & Dedicated Event Dossiers (`/live-earth`, `/events`, `/events/[slug]`)**
   - Real-time cached server-side aggregation of **USGS Earthquake Hazards GeoJSON** and **NASA EONET v3** active natural hazards merged with curated landmark geological events, with full internal dossiers, regional NASA GIBS WMS imagery, timelines, audio briefings, and transparent fallback notices.
4. **Earth Stories & Synchronized Audio Experiences (`/stories`, `/stories/[slug]`, `/audio`)**
   - **3 Audience Tiers** (`Stories for Young Explorers`, `Stories for Everyone`, `Advanced Scientific Stories`) across **all 16 required categories**.
   - **18 Real Spoken MP3 Narrations** (16 English + Arabic & Spanish editions) with play/pause, seek scrubber, speed (`0.75x`–`2x`), volume/mute, chapter cue jumps, sentence-level synchronized interactive transcripts, and persistent playback resume.
5. **Historical Earth Timeline (`/timeline`) & Knowledge Library (`/library`, `/discover/[slug]`)**
   - 12 chronological geological epochs from **4.54 Ga Solar Nebula Accretion** to the **Modern Satellite Era**, explicitly distinguishing *Established Fact*, *Radiometric Consensus*, and *Active Research*.
6. **10-Level Educational Quiz System (`/quizzes`, `/quizzes/level/[level]`)**
   - **10 Progressive Levels** (`Level 1: Earth Explorer Beginner` to `Level 10: Master of Earth Science`) with **110 source-verified questions** across 15 Earth science disciplines, server-side answer concealment & grading, immediate per-question explanations + primary agency links, progression locks (`>= 70%`), persistent DB attempts, XP, and badges.
7. **15-Language Localization & Full Arabic RTL**
   - Complete UI localization across `en`, `ar` (full `dir="rtl"`), `es`, `fr`, `de`, `pt`, `zh`, `hi`, `ja`, `ko`, `ru`, `tr`, `id`, `bn`, and `sw`, clean URL prefix routing (`/ar/stories`, `/es/atlas`, etc.) via `src/proxy.ts`, native `Intl` formatting, and explicit fallback notices when untranslated body text is shown in English.
8. **Authentication, RBAC, Admin CMS & API Integrations Center (`/admin`, `/admin/integrations`)**
   - Argon/Bcrypt password hashing (`bcrypt` cost 12), `HttpOnly` signed JWT + revocable DB `Session` tokens, account lockout protection, CSRF Origin verification, rate limiting, role-based access (`VISITOR`, `USER`, `EDITOR`, `ADMIN`), immutable `AdminAuditLog`, and live server-side API connection diagnostics.

---

## Quick Start

```bash
cd /home/user/terratales

# 1. Install dependencies
npm install

# 2. Configure environment (copy .env.example -> .env and set AUTH_SECRET)
cp .env.example .env
# Generate a strong 32-byte secret: openssl rand -hex 32

# 3. Apply Prisma database migrations & seed verified scientific content
npx prisma migrate deploy
npm run db:seed

# 4. Run TypeScript check, Unit/Integration tests, Production Build & Server
npm run typecheck
npm test
npm run build
npm run start -- -H 0.0.0.0 -p 3000
```

---

## Documentation Index

- [`docs/architecture.md`](./docs/architecture.md) — System architecture, routing, caching, and module organization
- [`docs/security.md`](./docs/security.md) — Authentication, RBAC, session cookies, CSP/headers, rate limiting, and child-privacy safeguards
- [`docs/database.md`](./docs/database.md) — Normalized 26+ entity relational schema, ER overview, migrations, and seeding
- [`docs/data-sources.md`](./docs/data-sources.md) — Verified satellite layers, live agency APIs, attribution rules, and fallback behavior
