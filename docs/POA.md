# Plan of Action: Portfolio Redesign

> A living checklist. Tick items as they finish and add new ones at the bottom of the right phase.
> **Keep it current** together with [SESSION_CONTEXT.md](SESSION_CONTEXT.md).

_Last updated: 2026-11-11_

## Goal

Replace the 2025 portfolio with a site that presents Samyak Goel as a **Senior Security Engineer, detection & response**. It should meet Apple's level of craft, keep the mountain motif, and tell the truth about depth versus breadth. It must work for everyone in security, from L1 analysts to CISOs.

## Phase 0: Groundwork ✅

- [x] Explore the old site and the GitHub repo (they are identical)
- [x] Capture Samyak's profile, evidence and constraints in `PRODUCT.md`
- [x] Decide the stack: plain HTML/CSS/JS on Netlify

## Phase 1: Direction ✅

- [x] Direction round → **Apple keynote page** (black stage, huge type, one idea per scroll)
- [x] Quality bar → apple.com/vision-pro, /macbook-pro, /privacy
- [x] Direction contract written to `.impeccable/surfaces/public-index-html.md`

## Phase 2: Content ✅

- [x] Hero: name, "Detection & response.", one-line lede, writing and resume links
- [x] Statement that lights up word by word as you scroll
- [x] Evidence: 36+ XQL detections · ~90% PowerShell FP reduction · 1 XDR bypass taken apart · 0→1 SOC IR process
- [x] Depth: three pillars on an elevation profile (Core / Established / Emerging) + "still ahead" list
- [x] Work: F1 Infotech (Beltron), Swan Solutions (MCX), B.Tech LPU
- [x] Field notes: XDR bypass, Hunting the noise, SOC process from zero
- [x] Writing: 19 Medium titles in three shelves
- [x] Credentials with Verify links
- [x] Contact: email, LinkedIn, Medium, resume

## Phase 3: Build ✅

- [x] `public/index.html`, `public/assets/site.css`, `public/assets/site.js`
- [x] SVG mountain ridges with parallax and a reduced-motion fallback
- [x] Removed chatbot, old pages, jQuery/anime.js, unused images
- [x] `netlify.toml`: publish `public/`, redirects for old URLs, security headers (CSP, HSTS, nosniff, frame-deny, etc.)
- [x] Social share image `og.png`, favicon
- [x] New resume wired in; `/files/resume.pdf` redirects to it

## Phase 4: Review ✅

- [x] Desktop and mobile captures
- [x] Automated design check (clean; documented false positives suppressed)
- [x] Independent review, pass 1 → 8 fixes applied (contact layout, portrait, kicker labels, writing links, OG image, field-note card, one-line lede, mobile nav)
- [x] Independent review, pass 2 → 6 resolved, 2 partial; 2 regressions found and fixed
- [x] New portrait `SAM.jpeg` wired in
- [x] Write `DESIGN.md` + `.impeccable/design.json` (design system record)

## Phase 5: Ship ✅

- [x] Security pass (secrets, metadata, links, headers) + security.txt, 404, robots/sitemap
- [x] Commit branch `redesign`
- [x] Push branch
- [x] Open PR #1: https://github.com/Saaamyak/Sam-Portfolio/pull/1
- [x] Netlify deploy preview built: https://deploy-preview-1--samyakportfolio.netlify.app
- [x] Verified on preview: security headers, redirects, 404, docs not public
- [x] Samyak reviewed the preview → split client/company work per role, removed nav Resume button
- [ ] Check headers at securityheaders.com (target: A)
- [x] Merge to `main` → live at samyakportfolio.netlify.app (2026-10-07)

## Repo hygiene ✅ (2026-10-08)

- [x] Internal files (`.impeccable/`, `PRODUCT.md`, `DESIGN.md`) kept local only
- [x] README.md added
- [x] Merged/old branches deleted (`redesign`, `Test-Portfolio`)

## Projects: FWallSim ✅ (2026-10-27)

- [x] Understand FWallSim (FortiGate-style simulator, 13 labs + 6 challenges, GUI + CLI, Packet Walk, browser-only); built by Samyak, public repo github.com/Saaamyak/fwallsim
- [x] Option A: Projects section on the home page with screenshots from the repo, "Launch the simulator" + "Source on GitHub"; nav gets Projects
- [x] Previewed and merged (PR #2, 2026-10-27); live on the site
- [ ] Later (option C): host at `/fwallsim` on the portfolio domain (Vite `base: '/fwallsim/'`), plus a `/projects/fwallsim` case-study page

## Repo made professional ✅ (2026-10-27)

- [x] Description, website link, topics
- [x] Wiki + Projects tabs off; auto-delete merged branches
- [x] Secret scanning + push protection + Dependabot alerts on
- [x] GitHub Pages disabled (it was a duplicate public site exposing the docs)
- [x] Docs moved to `docs/`; SECURITY.md; dead CSS removed; .gitignore tidied

## Live-site review fixes ✅ (2026-10-27)

- [x] Nav aligned with the content edge
- [x] Counters: fallback so they never stick on a wrong number; real values for screen readers
- [x] Field-note lead card: ridge no longer behind the text on mobile
- [x] Stale-CSS bug from Samyak's recording: assets revalidate every visit; CSS/JS versioned with `?v=`
- [x] Merged (PR #3, 2026-11-11); live

## iPhone apps + Babuk field note ✅ (2026-12-03)
- Projects: `.apps` block with Pinglet and ClothLedger cards (`assets/projects/{pinglet,clothledger}/`).
- Field notes: `.note--wide` fourth note, Babuk ransomware containment and cleanup.

## Resume ATS + Antisyphon certs ✅ (2026-12-05)
- Resume tuned for ATS (PR #8): visible contact links, security keywords added.
- Credentials: "SOC Core Skills" replaced by Active Defense & Cyber Deception and SOC Detection Engineering (Antisyphon), certificate PDFs in `files/certs/`.
- PCDRA now links to a hosted PDF, ISC2 CC and MITRE ATT&CK v13 to Credly (no more LinkedIn/Drive links).
- CV folder: single CV, same name and file as the site download.

## Professional CV rewrite ✅ (2026-12-18)
- New single CV (plain tone, 2 pages, ATS-clean) replaces the site resume. See SESSION_CONTEXT decision log.

## Next: improvement backlog (agreed 2026-11-11)

- [ ] Writing section: show latest Medium posts (RSS)
- [ ] JSON-LD Person schema; apple-touch-icon; Trusted Types in CSP
- [x] Sync site with the concise CV: new PDF, NCB added, Beltron delivered (2026-11-11)
- [ ] Case-study pages for the three field notes
- [ ] FWallSim page with the demo GIF
- [ ] "How I work" / architecture section
- [ ] Custom domain; self-hosted font; dark-background photo; mobile menu
- [ ] Later: Astro migration; CI checks (links, a11y, Lighthouse)

## Next: design improvements (after go-live)

- [ ] Samyak to share ideas; plan the next round here

## Later / nice to have

- [ ] Renew `security.txt` Expires before 2027-10-07

- [ ] Dark-background portrait (or cut-out) so the photo blends into the black stage
- [ ] Make the mountain in the XDR field-note card more visible

- [ ] Self-hosted display font so non-Apple devices keep the same look
- [ ] Pinned (sticky) number moments, MacBook Pro style
- [ ] Richer ridge art: haze between layers, rim light at dawn
