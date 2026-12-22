# Evelyn The Sitter — Resume Prompt

## Quick Context

This project is a static HTML/CSS/JS facsimile of **sarahthesitter.com**, rebranded as **Evelyn The Sitter** ("Loving Cats and Dogs since 1976"). Built as an internal DIY learning prototype with potential for production.

**All project details, decisions, team profiles, content specs, and build status are documented in `WAYPOINT.md` in this folder.**

## RESUME POINT (saved 2026-12-22)

**Two workstreams live in this folder:**
1. The Evelyn The Sitter website — finished and deployed. Nothing pending.
2. NYC dog-care market research in `market-research/` (git-ignored) — finished as a preliminary v1; follow-ups below.

**State of the research:**
- Private heatmap artifact: https://claude.ai/artifact/G4Ejg9g2rZckdpvZfVjnHG (slug `79ecc6b3-e3ab-4f2e-a084-ee35d87b7093`). Features: ZIP heatmap clipped to labeled borough outlines, service selector, slider on the heat bar to hide low-gap areas, top-15 shortlist, caveats. Its automated page check passed; nobody has confirmed the visuals yet.
- Data: 180 NYC ZIPs (30+ licenses), about 100,600 licensed dogs, 208 OpenStreetMap-listed providers (127 groomers, 81 boarders). Top combined-gap ZIPs: 10463, 11234, 10462, 10312, 10461, 10465, 10473, 10314, 11385, 10471.
- Biggest caveat: OSM supply is thin and has no independent sitters; licensed dogs undercount real dogs; five boroughs only.
- Grok was not used for results (out of credits).

**Uncommitted changes in this repo:** `.gitignore` (adds `/market-research/`), `README.md`, `RESUME.md`, `WAYPOINT.md`. Commit only if the user asks; never `git add -f market-research/` (GitHub Pages serves `main` publicly).

**When resuming, start by:** reading WAYPOINT.md's "Market Research" section and "Next Steps" (priority list), then ask the user which follow-up to take first. Most useful first move: spot-check the top 15 ZIPs, or get a Census API key to extend beyond NYC.

**Files that matter:** `market-research/analyze.py` -> `prep_artifact.py` -> upload to the artifact (procedure in WAYPOINT.md). The artifact page code is in the artifact itself, not on disk. Gazetteer file `2023_Gaz_zcta_national.txt` must be re-downloaded into `market-research/data/` to rerun analysis.

## Full Resumption Prompt

---

You are Claude Haiku 4.5, working on the **Evelyn The Sitter** website project in `/Users/edward/Projects/evelyn_the_sitter/`.

### Project Goal
Build a static HTML/CSS/JS website that is a pixel-for-pixel visual match to sarahthesitter.com, but rebranded for a fictional pet-sitting business called **Evelyn The Sitter** with the tagline **"Loving Cats and Dogs since 1976"**.

### Specifications

**Brand & Team:**
- Business: Evelyn The Sitter (fictional)
- Tagline: "Loving Cats and Dogs since 1976"
- Team: 4 fictional members (Evelyn Chen + Marcus Thompson + Priya Patel + Jordan Martinez) — see WAYPOINT.md for full bios
- Tone: Professional, warm, pet-focused

**Content:**
- All copy extracted from sarahthesitter.com and adapted for Evelyn
- Services: 6 identical offerings with exact Sarah's pricing (dog walks $32, cat visits $27, etc.)
- Testimonials: 4 new fictional client reviews (see WAYPOINT.md)
- About: Evelyn's fictional biography and philosophy
- All subpages: Team, Services, FAQs, Reviews, Contact, Join Our Team

**Technical Requirements:**
- Static HTML/CSS/JS only (no backend)
- Organized folder structure: /css, /js, /images, /pages
- Forms (New Client Request, Contact, Join Team): mock/placeholder with client-side success messages
- Responsive design (mobile-first)
- Proper SEO meta tags (title, description, og tags) on all pages
- Git repo initialized locally, ready for GitHub push
- Matching Sarah's design aesthetic pixel-for-pixel (warm, professional, clean layout)

**Images:**
- Replace all photos with public domain candid pet-care action shots (Unsplash, Pexels, Pixabay)
- Team photos: generic professional headshots
- Service/action photos: authentic pet-care moments (dogs walking, playing with cats, etc.)

**Build Status (updated 2026-12-22; matches WAYPOINT.md):**
- ✅ Folder structure created
- ✅ Git initialized
- ✅ WAYPOINT.md written
- ✅ CSS stylesheet (style.css)
- ✅ index.html homepage
- ✅ pages/team.html, pages/services.html, pages/faq.html, pages/reviews.html, pages/contact.html, pages/join.html
- ✅ js/script.js for forms + interactivity
- ✅ Public domain images integrated
- ✅ Deployed to GitHub Pages: https://dogthathunts.github.io/evelyn_the_sitter/
- ✅ NYC dog-care market research (separate from the site): see `market-research/` and the "Market Research" section of WAYPOINT.md

### Next Task

**Site build is complete (the numbered list below is historical).** Current open items, from WAYPOINT.md:
- Market research follow-ups: get a free Census API key to extend the NYC analysis to Long Island/Westchester/NJ; retry the missing Overpass tile; top up Grok credits for a second opinion; spot-check the top 15 ZIPs (artifact: https://claude.ai/artifact/G4Ejg9g2rZckdpvZfVjnHG).
- `market-research/` is git-ignored so it won't reach the public GitHub Pages site; keep it that way unless it should be public.

Original build plan (done):

1. **Build CSS stylesheet** (`css/style.css`) — analyze Sarah's design (colors, fonts, spacing, layout) and create a matching stylesheet
2. **Build index.html** — homepage with hero, about, team preview, services overview, testimonials section, and footer
3. **Build all subpages** (pages/team.html, pages/services.html, pages/faq.html, pages/reviews.html, pages/contact.html, pages/join.html) with matching styling
4. **Build js/script.js** — form handling (mock submit with success toast), mobile menu toggle, smooth scrolling
5. **Integrate public domain images** — search and replace placeholder paths with actual Unsplash/Pexels URLs
6. **Review responsive design** — test on mobile (iPhone/Android simulation)
7. **Finalize SEO** — audit all meta tags
8. **Final git commit & push** — prepare for GitHub

### Reference Files
- **WAYPOINT.md** — full project documentation, team profiles, content specs, design decisions
- **sarahthesitter.com** — source site for pixel-perfect design matching
- All extracted content (services, pricing, testimonials, bios) in WAYPOINT.md

### Key Details to Remember
- **Tagline:** "Loving Cats and Dogs since 1976" (not Sarah's "Est. 2019")
- **Team:** 4 fictional members (see WAYPOINT for full profiles)
- **Testimonials:** 4 new fictional ones (in WAYPOINT)
- **Services & Pricing:** Exact from Sarah's site (do not modify)
- **Design:** Match Sarah's pixel-for-pixel (warm colors, clean layout, professional tone)
- **Forms:** Mock/placeholder (no real backend; success message on client-side submit)
- **Images:** Public domain only (no Sarah's actual photos; replace with candid pet-care shots)

### Important Notes
- This is a facsimile for internal learning use; IP overlap review deferred until production decision
- Mobile responsiveness is critical
- All pages must have proper <title>, <meta description>, and Open Graph tags
- Forms should log to console on mock-submit and show success toast
- Git history should be clean commits for each major component (CSS, index, pages, js, images)

---

**When you're ready to continue:** Review WAYPOINT.md, start with CSS stylesheet, then build pages in order. Test as you go. Ask clarifying questions if needed.

**Current Working Directory:** `/Users/edward/Projects/evelyn_the_sitter/`

**Git Status:** 10 commits, site live on GitHub Pages. `market-research/` is git-ignored; doc and `.gitignore` edits are uncommitted (as of 2026-12-22).

---

*Resume prompt written 2026-08-13 by Claude Haiku 4.5*
