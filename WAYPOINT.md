# Evelyn The Sitter — Project Waypoint

**Project Date:** 2026-08-13  
**Status:** Initial build phase  
**Model:** Haiku 4.5  

## Project Overview

**Evelyn The Sitter** is a static HTML/CSS/JS facsimile of sarahthesitter.com, rebranded and adapted for a fictional pet-sitting business. Built as an internal DIY learning project with potential for production deployment.

### Brand Identity
- **Business Name:** Evelyn The Sitter
- **Tagline:** "Loving Cats and Dogs since 1976"
- **Service Areas:** Generic (not location-specific)
- **Team Size:** 4 fictional staff members (Evelyn + 3 team leads)
- **Aesthetic:** Pixel-for-pixel match to Sarah's design (warm, professional, pet-focused)

## Source Material

All content extracted from https://www.sarahthesitter.com on 2026-08-13, then adapted for Evelyn's fictional brand.

### Key Borrowed Elements
- **Services:** 6 identical offerings (dog walks, cat visits, adventures, vacation packages, specialty animals, house sitting)
- **Pricing Structure:** Exact pricing extracted from Sarah's site
- **Layout & Navigation:** Matching structure (hero, about, team, services, testimonials, footer)
- **Brand Voice:** Professional, pet-centric, emphasizing personalized care
- **All Subpages:** Team profiles, FAQs, Contact, Join Our Team, Client Reviews

### Adaptations
- **Team Profiles:** 4 new fictional characters replacing Sarah's 6 staff
  - Evelyn (Owner & founder)
  - Marcus (Lead Trainer & Senior Sitter)
  - Priya (Cat Specialist & Operations)
  - Jordan (Adventure Guide & Community Lead)
- **Testimonials:** New fictional client testimonials (4 total)
- **Credentials:** Generic credentials (CPR, bonded/insured, PetTech certifications) — same framework as Sarah's
- **About Section:** Evelyn's fictional biography and philosophy

## Folder Structure

```
evelyn_the_sitter/
├── index.html                 # Homepage (hero, about, team, services, testimonials)
├── css/
│   └── style.css             # Main stylesheet (all pages)
├── js/
│   └── script.js             # Forms, navigation, interactivity
├── images/
│   ├── team/                 # Placeholder names for public domain team photos
│   ├── services/             # Action shots (placeholder structure)
│   ├── logo.png              # Placeholder for Evelyn logo
│   └── favicon.ico
├── pages/
│   ├── team.html             # Detailed team profiles
│   ├── services.html         # Full service menu + pricing
│   ├── faq.html              # FAQs & Policies
│   ├── reviews.html          # Client testimonials
│   ├── contact.html          # Contact form (mock)
│   └── join.html             # Join Our Team recruitment
├── market-research/          # NYC dog-care gap analysis (2026-12-22); NOT part of the site, git-ignored
│   ├── analyze.py            # Scoring script (reads data/, writes analysis.json)
│   ├── prep_artifact.py      # analysis.json -> zips_scored.json (+borough) and supply_summary.json
│   ├── boros_simplified.json # Borough outlines used by the artifact map
│   ├── data/                 # dogs.json (NYC licenses by ZIP) + tile*.json (OpenStreetMap providers)
│   ├── zips_scored.json      # Output: 180 ZIPs with gap scores
│   ├── supply_summary.json   # Output: provider/dog totals
│   └── grok_prompt_unused.txt # Prompt prepared for Grok (account had no credits)
├── .gitignore
├── README.md                 # Project overview
├── WAYPOINT.md               # This file
└── RESUME.md                 # Resume prompt for continuation
```

## Build Status

### ✅ COMPLETED — Live on GitHub Pages

**Live Site:** https://dogthathunts.github.io/evelyn_the_sitter/

- [x] Folder structure & git initialization
- [x] Content extraction from sarahthesitter.com
- [x] Fictional team creation (4 members)
- [x] CSS stylesheet (style.css) — warm, professional aesthetic
- [x] index.html — homepage with all sections
- [x] js/script.js — mobile menu, form handling, smooth scrolling
- [x] All 6 subpages (team, services, faq, reviews, contact, join)
- [x] 10 public domain images from Pexels (all JPEGs, CC0 license)
- [x] GitHub repo created and pushed
- [x] GitHub Pages enabled and deployed
- [x] SEO meta tags on all pages
- [x] Form validation & mock submit handlers
- [x] Mobile responsiveness (tested via CSS)
- [x] Documentation (WAYPOINT, RESUME, README)
- [x] IMAGE_PLACEHOLDERS.md guide

### Final Commit Log
```
b818307 fix: replace broken image downloads with valid Pexels images
9fa8e8e trigger: GitHub Pages rebuild with images
5273773 feat: add service-specific images and integrate into services page
e7d2ec4 feat: add public domain pet care placeholder images from Unsplash
ed351f7 docs: add image placeholder guide with sourcing recommendations
92a3104 docs: add image directory structure for public domain photos
08b608c feat: add all subpages (team, services, contact, faq, reviews, join)
1bd8971 feat: add core site files (css, js, homepage)
1c6e01a docs: add project waypoint and resume prompt
c05a36e Initial project setup
```

## Technical Decisions

**Static Site Approach:**
- No backend; all forms mock-submit with client-side success message
- New Client Request Form → console log + success toast
- Contact Form → console log + success toast
- Join Our Team form → same pattern

**Design System:**
- CSS: Custom stylesheet matching Sarah's warm, professional palette
- Layout: Responsive flexbox/grid (mobile-first approach)
- Forms: HTML5 validation + custom JS handlers
- Navigation: Sticky header with mobile hamburger menu

**Public Domain Images:**
- Team photos: Generic professional headshots (Unsplash/Pexels)
- Action shots: Candid pet-care moments (walking dogs, playing with cats)
- Service illustrations: Simple, warm imagery matching Sarah's tone

**SEO & Metadata:**
- Unique title + meta description per page
- Canonical URLs (placeholder structure)
- Open Graph tags for social sharing
- No analytics yet (static build)

## Fictional Team Profiles

### Evelyn Chen (Owner & Founder)
- **Title:** Founder & Cuddles Captain
- **Bio:** Founded Evelyn The Sitter in 1976 with a mission to provide loving, personalized pet care. Background in organizational psychology and animal behavioral science. Lifelong pet advocate with 4 rescue cats and 2 dogs.
- **Credentials:** Bonded & Insured, Animal Red Cross CPR, PetTech PetSaver
- **Philosophy:** "Every pet deserves a guardian who understands their unique personality."

### Marcus Thompson (Lead Trainer & Senior Sitter)
- **Title:** Lead Trainer & Senior Sitter
- **Since:** 2015
- **Bio:** 10+ years of professional pet care. Specializes in behavior training and anxious pet care. Marathon runner who brings adventure energy to every visit.
- **Credentials:** Professional Pet Sitter (ASPCA), CPR Certified, Anxiety-Focused Care Specialist

### Priya Patel (Cat Specialist & Operations Lead)
- **Title:** Cat Specialist & Operations Lead
- **Since:** 2018
- **Bio:** Former veterinary assistant with deep expertise in feline behavior and health. Multilingual (English, Spanish, Mandarin). Manages scheduling and client relations.
- **Credentials:** Bonded & Insured, Veterinary Assistant (5 years), PetTech Certified

### Jordan Martinez (Adventure Guide & Community Lead)
- **Title:** Adventure Guide & Community Lead
- **Since:** 2019
- **Bio:** Outdoor enthusiast with expertise in enrichment activities. Leads Evelyn's community outreach programs. Fluent in Spanish.
- **Credentials:** Bonded & Insured, Wilderness First Aid, Adventure Dog Trainer

## Content Specifications

### Services (Extracted Pricing from Sarah's Site)
1. **Dog Walk Visit** — $32 (40 min); $64 (80 min)
2. **Meow Meow Visit (Cat Care)** — $27 (25 min); $54 (50 min)
3. **Doggy Adventure Visit** — $70 (90 min)
4. **Vacation Visit Packages** — Custom (breakfast/midday/dinner/bedtime); Overnight $105 (M-Th) / $115 (F-Su)
5. **Specialty Animal Visits** — Custom quotes (rabbits, birds, bearded dragons, etc.); Medical care available
6. **House Sitting & Plant Care** — Custom quotes

**Additional Fees (Standard):**
- +$10 per additional dog
- +$5 per additional cat
- +$10 before 9am / after 5pm
- +$13 weekends
- +$16 holidays

### Testimonials (Fictional)
1. *"Evelyn was recommended by our vet and she's been a lifesaver during our travels. Our anxious dog is visibly calm and happy when she visits."* — Marcus, Columbus
2. *"Professional, trustworthy, and genuinely loves animals. We wouldn't trust anyone else with our three cats."* — The Johannsens
3. *"Best investment we've made for our pets' happiness. The team is incredible."* — Sarah K., Cincinnati
4. *"Our senior dog looks forward to adventure visits. Evelyn's care has added years of joy to his life."* — Robert M.

## Market Research: NYC Dog Care Gaps (2026-12-22)

**Goal:** find Greater NYC areas where demand for dog sitting/grooming is underserved by existing providers, ending in a heatmap artifact.

**Deliverable:** private artifact "NYC Dog Care: Where Demand Outruns Supply" — https://claude.ai/artifact/G4Ejg9g2rZckdpvZfVjnHG (heatmap by ZIP, service toggle, top-15 shortlist, caveats). Private to the owner until shared. 2026-12-22 update: map is clipped to labeled borough outlines (NYC Open Data Borough Boundaries `gthc-hcne`, simplified, stored as the artifact's `boros` dataset), and a slider over the heat bar hides map areas and ZIP dots scoring below the chosen gap score (the top-15 table is unaffected).

**Method (all in `market-research/`):**
- Demand = active NYC dog licenses per owner ZIP (NYC Open Data `nu7n-tubp`, licenses expiring after 2026-01-01; data runs through 2025-12-31 issuance). ZIPs with fewer than **30** licenses are excluded (cutoff lowered from 100 on 2026-12-22; added 11 ZIPs, only one in Manhattan: 10162).
- Supply = groomers (`shop=pet_grooming`) and boarders (`amenity=animal_boarding`) from OpenStreetMap via Overpass: 208 listings (127 grooming, 81 boarding). Each ZIP's supply uses a distance-weighted count (sigma 1.5 km) of providers near the ZIP centroid.
- Gap score = percentile (0-100) of licensed dogs per weighted nearby provider; separate scores for grooming, boarding, and combined.
- Result: 180 ZIPs, about 100,600 licensed dogs. Top combined-gap ZIPs: 10463 (Bronx), 11234 (Brooklyn), 10462 (Bronx), 10312 (Staten Island), 10461 (Bronx), 10465 (Bronx), 10473 (Bronx), 10314 (Staten Island), 11385 (Queens), 10471 (Bronx). The artifact shows the top 15.

**Known limits (important):**
- OSM has far fewer providers than really exist, so low-supply ZIPs partly reflect unmapped businesses. Independent sitters/walkers (Rover, Wag) are not captured by any free source.
- Licensed dogs (about 100k) badly undercount the ~425,000 NYC dogs cited by StreetEasy from NYC EDC; compliance likely varies by neighborhood.
- Five boroughs only. Long Island, Westchester and New Jersey are not covered: only NYC licenses dogs, and the Census API now needs a free key (not obtained).
- Supply is assigned by distance from ZIP centroids, not ZIP boundaries. Treat results as a lead list to spot-check on Google Maps/Yelp, not a confirmed shortage.
- Grok CLI (`@xai-official/grok` 1.0.116, installed and signed in) was tried first but returned 402 (out of credits); none of the results use it. Web search found no current NYC groomer wait-time data.

**To rerun:** `cd market-research && python3 -I analyze.py`. It also needs the Census ZCTA gazetteer (`2023_Gaz_zcta_national.txt`, from the 2023 Gazetteer ZIP on census.gov; not stored here): place it in `market-research/data/`. The script writes `analysis.json` to the current directory; the artifact also adds a `borough` field by ZIP prefix.

**Deployment safeguard:** GitHub Pages serves `main`. `/market-research/` was added to `.gitignore` on 2026-12-22 (change is uncommitted), so `git add -A` will not pick it up. Remove that line only if the research is meant to be public.

**Refreshing the artifact after a rerun:** `analyze.py` then `prep_artifact.py` produce `zips_scored.json` and `supply_summary.json`. Upload them with the artifact tools as assets and repoint `datasets/zips` and `datasets/supply` at the new `/_blob/` URLs (the artifact's `boros` dataset needs no change; its source is `boros_simplified.json`). The artifact slug is `79ecc6b3-e3ab-4f2e-a084-ee35d87b7093`. Page code lives in the artifact's `files/index.html`, not on disk.

**Environment state at 2026-12-22:** Grok CLI installed (`npm i -g @xai-official/grok`, v1.0.116) and signed in, but out of credits (402). Headless use needs `--allow WebFetch --allow WebSearch`, `--disallowed-tools bash,write,edit`, and `--permission-mode dontAsk`, or it stalls on approvals. Mac mini reachable as `ssh macmini` (Ollama on port 11434; load average was very high when last checked). Census API now needs a key; Overpass is often at capacity (use small tiles, a `User-Agent`, and retries).

**Open follow-ups:** get a free Census API key to extend to the suburbs; retry Overpass for the missing tile (Nassau/west Suffolk); top up Grok credits for a second opinion; spot-check the top 15 ZIPs.

## Notes for Continuation

- **IP Overlap:** Content/structure mirrors Sarah's site; currently for internal use only. Review for any direct copy before production deployment.
- **Image Sourcing:** Prioritize Unsplash, Pexels, Pixabay for candid, authentic pet-care action shots.
- **Mobile Testing:** Test all pages on mobile (iPhone 12, Android Samsung) before GitHub push.
- **Form Behavior:** Mock forms currently log to console; can be wired to backend email service (Formspree, Basin) later.
- **Time To Pet Integration:** Currently listed as "Coming Soon" placeholder; can be added if real integration needed.

## Next Steps

**Website build:** complete and live (steps below were done in August 2026). Remaining optional items: mobile device testing; wiring forms to a real backend (Formspree/Basin); IP-overlap review before any production use.

**Market research plan (as of 2026-12-22), in priority order:**
1. Spot-check the top 15 ZIPs on Google Maps/Yelp for real groomer and boarder counts (the OSM supply data is thin, so this is the main validity check).
2. Retry the Overpass tile for Nassau/west Suffolk (`40.55,-73.50,40.80,-73.00`, previously failed) and re-run `analyze.py`.
3. Get a free Census API key (user signs up; do not use their email without asking) to add households/income and extend demand estimates to Long Island, Westchester and northern NJ, flagged low confidence.
4. Top up Grok credits and rerun `market-research/grok_prompt_unused.txt` headless as a second opinion (see environment notes above).
5. Decide whether to share the artifact; it is private to the owner now.
6. Commit the doc and `.gitignore` changes when the user asks (nothing from this session is committed).

*Original build steps (done):* CSS stylesheet, index.html, six subpages, public domain images, form handlers, responsive review, SEO metadata, git push.

---

**Last Updated:** 2026-12-22 (added NYC market research section)  
**Maintained By:** Claude Haiku 4.5 (site build); Claude Sonnet 5.5 (market research)
