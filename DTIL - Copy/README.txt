CLUBNEX — FRONTEND DEMO (P0–P4 + CLUB NOVA)

Files
- index.html: app shell, accessible mobile-navigation button, metadata and demo warning
- style.css: responsive UI, interaction/focus states, reduced-motion support, P1–P4 visual polish
- script.js: club directory, search/filter, club pages, applications/status lookup, events/calendar/registration,
  announcements/resources, demo authentication, student dashboard and admin workspace
- ClubNex-logo-icon.png: brand icon
- Club Nova added to the club directory, homepage featured communities, club profile and join flow.
  Includes its supplied environmental mission and sample sustainability activities.

Included improvements
P0 — Core validation and mobile-navigation behavior
P1 — Premium featured-club cards and demo-content notice
P2 — Global focus, hover/press, disabled-state and reduced-motion polish
P3 — Club search/filter result count, category pressed states, clear/reset and empty state
P4 — Student application status timeline and clearer dashboard states

Demo limitations / security
- All club/event/announcement/team information is sample content until verified by the college.
- Data is stored in browser localStorage only; it does not sync between users or devices.
- Authentication and role checks are simulated in client-side JavaScript. Demo credentials are visible in the login screen.
- Passwords use a simple demo hash and are NOT secure.
- Do not collect or store real student data. A production deployment needs backend authentication,
  authorization, database access controls, validation, privacy controls and secure hosting.
- Event registration and application confirmations are local demo actions; no email is sent.
- Resource cards are labels only; no files are attached.

Verification performed for this audit
- JavaScript syntax check: PASS
- HTML parser check: PASS; no duplicate IDs in static shell
- ZIP integrity: PASS
- Browser runtime smoke test: BLOCKED by environment navigation restriction; not verified
