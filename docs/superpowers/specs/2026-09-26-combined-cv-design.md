# Combined CV Design — TripBlogger + Experience

**Date:** 2026-09-26  
**Format:** One-page English LaTeX PDF (Jake’s Resume template)  
**Source repo:** `Personal_Infomation`  
**Approved approach:** Dual-pillar (equal weight Experience + TripBlogger)

## Goal

Ship a single apply-ready CV that foregrounds the two strongest signals:

1. **~2 years production experience** at Net Viet Software Solutions  
2. **TripBlogger** as the flagship TypeScript / NestJS / Expo project  

Existing split CVs (`Experience_en.tex`, `Project_en.tex`) stay unchanged.

## Non-goals

- Vietnamese version (out of scope for this deliverable)  
- HTML / GitHub Pages viewer updates  
- Including pet_store on this PDF  
- Redesigning the LaTeX template look

## Output

| Artifact | Path |
|----------|------|
| New source | `Combined_en.tex` (repo root, same preamble as `Experience_en.tex`) |
| Optional PDF | `cv/pdf/Combined_en.pdf` if build tooling already used for siblings |

## Page structure (top → bottom)

1. **Header** — Luu Minh Nhieu; phone, email, LinkedIn, GitHub (same as `Experience_en.tex`)  
2. **Summary** — 1–2 sentences: 2 years full-stack production; target NestJS / React / React Native; also Spring Boot / Android; TripBlogger as flagship side project  
3. **Technical Skills** — four compact lines: Languages; Backend; Frontend & mobile; Data & tools (merge stacks from job + TripBlogger; include Socket.IO)  
4. **Experience** — Software Engineer, Net Viet, Oct 2024 – Present, HCMC — **5 bullets**  
5. **Featured Project: TripBlogger** — section title at same visual weight as Experience — **4 bullets** + GitHub link  
6. **Education** — Ton Duc Thang University, Bachelor — Computer Networks and Data Communications, 2021–2025  
7. **Languages** — Vietnamese native | English CEFR B1 (Aptis, British Council, Oct 2024)

## Content draft

### Summary

Full-stack Software Engineer with **2 years** shipping production **web, mobile, and backend** features. Targeting **NestJS / React / React Native** roles; also ships **Spring Boot** and **Android** in production. Flagship side project: **TripBlogger** (travel platform monorepo).

### Experience bullets (Net Viet)

1. Own factory-floor features end-to-end — BA clarification, implementation, QA, and sprint release — across **Android**, **Flutter**, **React**, and **Spring Boot**.  
2. Built warehouse and quality-control flows: export/receipt/delivery slips, packing confirmation, and inspection wizards at **3** checkpoints with **AQL** grading, defect photos, and digital signatures.  
3. Hardened concurrent barcode scanning: moved inline SQL to **stored procedures**, added **connection pooling**, removed **N+1** queries, and used queues plus uniqueness constraints to stop race conditions and duplicate records.  
4. Sole developer of a **7**-dashboard executive **BI** platform (**React**/**TypeScript** + **Spring Boot**/**JPA**): **JWT** auth, hexagonal/feature-based layout, and **Docker** deployment.  
5. Shipped **RFID**-to-order mapping (**Flutter** + **Spring Boot**) with quantity validation, instant alerts, and **GitLab CI**; automated **SQL Server** → **Google Sheets** reporting so ops no longer export by hand.

### TripBlogger bullets

1. Built a travel platform as an **npm-workspaces** monorepo (**NestJS** API, **Expo** app, shared TypeScript package) so the same itinerary engine runs on server and client — optimistic UI cannot drift from the API.  
2. Implemented production-style auth: **JWT** access/refresh rotation with device-scoped, bcrypt-hashed tokens, **Google** sign-in, guest sessions, role/status **guards**, and tiered rate limiting.  
3. Integrated four map providers (OSRM, Overpass, Photon, Nominatim) behind **Redis** caches keyed by geohash, plus a day scheduler that reports opening-hours and travel conflicts instead of guessing.  
4. Shipped a **JWT**-authenticated **Socket.IO** feed that patches **TanStack Query** in place, and commerce (cart, guest checkout, COD, coupons) with atomic stock updates; covered by **Jest** unit tests.

### Skills (reference)

- **Languages:** TypeScript, JavaScript, Java, Python, SQL  
- **Backend:** NestJS, Spring Boot, Node.js, Express, FastAPI, TypeORM, REST, JWT, OAuth  
- **Frontend & mobile:** React, Expo/React Native, Flutter, Android (Java), Tailwind CSS  
- **Data & tools:** SQL Server, MongoDB, Redis, Socket.IO, Docker, Git, GitLab CI, Jest  

## Fit / overflow rule

Target **exactly one letter page**. If content overflows when compiled:

1. Shorten Summary to one sentence first  
2. Then trim Experience bullet 5 (RFID/Sheets) wording  
3. Do **not** drop TripBlogger below 4 bullets or Experience below 4 bullets without explicit user approval  

## Success criteria

- [ ] `Combined_en.tex` compiles to one page  
- [ ] Experience and TripBlogger read as equal pillars  
- [ ] No pet_store; education/languages remain one-liners  
- [ ] Contact and facts match `Experience_en.tex` / `Project_en.tex`  
- [ ] Existing Experience/Project TeX files untouched  
