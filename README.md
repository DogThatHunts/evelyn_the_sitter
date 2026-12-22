# Evelyn The Sitter

A static HTML/CSS/JS website for a fictional pet-sitting business. Built as a facsimile of sarahthesitter.com with the branding adapted to **Evelyn The Sitter** — *Loving Cats and Dogs since 1976*.

## 🌐 Live Site

**[https://dogthathunts.github.io/evelyn_the_sitter/](https://dogthathunts.github.io/evelyn_the_sitter/)**

## Quick Start (Local)

```bash
cd ~/Projects/evelyn_the_sitter
# Run local server
python3 -m http.server 8000
# Then visit: http://localhost:8000
```

## Project Structure

```
├── index.html                # Homepage
├── css/style.css            # Stylesheet
├── js/script.js             # Interactivity
├── images/                  # Photos (placeholders for public domain images)
├── pages/                   # Subpages (team, services, faq, reviews, contact, join)
├── market-research/         # NYC dog-care gap analysis (not part of the site; git-ignored)
├── WAYPOINT.md              # Full project documentation
├── RESUME.md                # Resumption prompt
└── README.md                # This file
```

## Pages

- **index.html** — Homepage (hero, about, team, services overview, testimonials)
- **pages/team.html** — Detailed team profiles (Evelyn, Marcus, Priya, Jordan)
- **pages/services.html** — Full service menu with pricing
- **pages/faq.html** — FAQs & Policies
- **pages/reviews.html** — Client testimonials
- **pages/contact.html** — Contact form (mock)
- **pages/join.html** — Join Our Team application (mock)

## ✅ Status: Complete

**Deployed and live on GitHub Pages**

- ✓ Responsive design (mobile-first)
- ✓ Mock forms with client-side success messages
- ✓ Clean, professional pet-care aesthetic
- ✓ Proper SEO meta tags on all pages
- ✓ 10 public domain images from Pexels (CC0 license)
- ✓ All pages integrated with images
- ✓ Git history with 10 commits

## Market Research (2026-12-22)

`market-research/` holds a separate analysis of where NYC dog sitting/grooming demand outruns listed supply (licensed dogs per nearby OpenStreetMap-listed groomer/boarder, by ZIP). It is preliminary and covers the five boroughs only. Method, limits and follow-ups are in the Market Research section of `WAYPOINT.md`; the heatmap is a private artifact linked there. **The folder is listed in `.gitignore` so it stays off the public site (GitHub Pages serves `main`); remove that line only if it should be public.**

## Brand

**Evelyn The Sitter**  
*Loving Cats and Dogs since 1976*

### Services
- Dog Walk Visits ($32)
- Cat Care Visits ($27)
- Doggy Adventures ($70)
- Vacation Packages (custom)
- Specialty Animal Care (custom)
- House Sitting & Plant Care (custom)

### Team
- **Evelyn Chen** — Founder & Cuddles Captain
- **Marcus Thompson** — Lead Trainer & Senior Sitter
- **Priya Patel** — Cat Specialist & Operations Lead
- **Jordan Martinez** — Adventure Guide & Community Lead

## Technical Stack

- HTML5 (semantic markup)
- CSS3 (flexbox/grid, responsive)
- Vanilla JavaScript (forms, navigation, interactions)
- Static site (no backend required)

## Deployment

✅ **Already deployed to GitHub Pages**

**Repository:** https://github.com/DogThatHunts/evelyn_the_sitter

**Live Site:** https://dogthathunts.github.io/evelyn_the_sitter/

GitHub Pages is enabled and automatically deploys from the main branch. Any pushes to `main` will update the live site within 30-60 seconds.

## Development Notes

- All forms are mocked; submit buttons show a success message without backend submission
- Images are placeholder paths; replace with actual public domain photos from Unsplash/Pexels/Pixabay
- CSS matches the warm, professional aesthetic of the source design
- Mobile testing recommended before production

## License

Internal use only. Facsimile created for learning/prototype purposes.

---

**Built with:** Claude Haiku 4.5  
**Last Updated:** 2026-12-22 (market research added)
