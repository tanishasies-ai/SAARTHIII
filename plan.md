# SAARTHI — Implementation and Design Plan

## Product approach

SAARTHI is a student-and-community research platform that treats Environment, Biodiversity, Geography and Community knowledge as one connected local system. Build on the initialized React 19 + TypeScript + Vite frontend, Express/tRPC API, Drizzle ORM and managed MySQL database. Use the starter's real Manus OAuth session contract and extend its schema with typed relational data models, migration/seed setup, role-aware server procedures, consent records, audit/version history, and safe public aggregate queries. Use Zod validation at the API boundary, explicit server-side authorization, parameterized Drizzle queries, public aggregates that suppress small cohorts, and local drafts for offline-friendly field entry. Keep public visitor access read-only; use authorized researcher/admin operations for verification, moderation and configuration.

Implement incrementally: first a coherent public and authenticated navigation shell with clearly marked seed demo data; then database-backed field collection and locality workflows; then consent-first surveys and memories, moderation, intervention logging and biodiversity; then Eco-Score/indices, maps, comparisons, analysis and exports; lastly administration, localization, privacy/accessibility review, tests and documentation. Preserve the separation between survey identity/consent and anonymous answer records. Use explicit sample-data provenance and never represent demo metrics as observed findings. Any capability that needs credentials, unavailable infrastructure or a larger production hardening effort must be reported plainly rather than faked.

## Design direction

- **Design movement:** Contemporary field-journal editorial design, combining civic science clarity with warm botanical restraint.
- **Core principles:** Make the next action obvious; translate research language into plain words; show evidence status and data provenance; keep touch controls generous and information calm.
- **Color philosophy:** Deep pine and teal signal stewardship and trust; pale sage and warm paper keep long data sessions approachable; restrained amber and coral identify caution and problems without alarm.
- **Layout paradigm:** A responsive fieldwork workspace, with a slim persistent navigation rail/sidebar on wide screens and compact bottom/action navigation on phones; dashboards pair a prominent locality/score story with scannable supporting evidence.
- **Signature elements:** A four-stream “watershed” motif converging into one system; leaf-like status chips; fine contour/field-note rules around maps and charts.
- **Interaction philosophy:** Actions have clear labels, confirmations for consequential changes, friendly validation and visible saved/sync states; use keyboard-operable controls and do not rely on color alone.
- **Animation:** Subtle 500–900 ms flow/pulse from four dimension nodes toward a shared hub on the home page; reduced-motion users see a static equivalent; small chart and card transitions only, no distracting looping motion.
- **Typography system:** A readable humanist sans such as system/Inter for interface and a restrained editorial serif for large headlines; use fluid scale, comfortable line length, strong focus styles, and no tiny chart labels.
- **Brand essence:** A practical field companion that connects local observations and community memory into usable sustainability insight. Personality: grounded, welcoming, evidence-minded.
- **Brand voice:** Plain, respectful, non-specialist language. Example: “Notice what connects.” / “Every observation adds a piece of the picture.”
- **Wordmark & logo:** Custom typographic SAARTHI wordmark paired with a small four-path convergence mark, rather than a stock leaf icon.
- **Signature brand color:** Deep forest teal, balanced by warm sage and paper neutrals.

## Architecture and structure

- `client/src/App.tsx`, `pages/`, `components/`, `contexts/`: routes, shells, reusable accessible controls and pages.
- `client/src/index.css`: shared responsive visual system, light/dark tokens, reduced-motion behavior and focus/contrast rules.
- `drizzle/schema.ts` and `drizzle/`: normalized schema and additive migration history, with timestamps and soft-delete/version patterns where appropriate.
- `server/db.ts`: database operations and transaction-aware domain queries.
- `server/routers.ts` and server domain modules: versioned `/api/v1` JSON endpoints plus tRPC procedures, role checks, validation, public aggregation and analysis.
- `shared/`: shared domain types, validation and pure calculations.
- `tests/`: deterministic unit tests for Eco-Score, Shannon diversity, correlations, before/after logic, role permissions and consent invariants.
- `README.md`, `plan.md`, `TODO.md`: setup, operations, user instructions, scope and implementation status.

## Material constraints

The hosted project has a managed MySQL database and server; dev and published environments share that database. Do not test by destructive database changes or reset user data. OAuth is Manus OAuth as supplied by the starter, not a custom email/password provider. No maps key is required for Leaflet/OpenStreetMap. Production email-based password reset, CAPTCHA, 2FA, remote media storage, robust PDF/XLSX generation, field-exact polygon editing, and complete tri-language translation may require external configuration or significant deployment-specific work; do not claim them unless actually implemented. Keep managed project analytics disabled to comply with the no-third-party-tracker requirement.
