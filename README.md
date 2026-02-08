# Living Loving Team — Website Redesign

Modern, responsive website for the Living Loving Team — Tampa Bay's premier real estate group.

## Live Site
https://loki-mamv.github.io/living-loving-team/

## Structure
- `index.html` — Single-file site (HTML + CSS + JS, no dependencies)
- Zero build step, zero frameworks

## Deployment
Hosted via GitHub Pages from the `main` branch root.

To deploy changes:
```bash
git add -A && git commit -m "Update site" && git push origin main
```
GitHub Pages will auto-deploy within ~60 seconds.

## Placeholder Images
All images use styled placeholder boxes with descriptive labels. Replace with real photos:
- **Hero**: Team group photo (Tampa waterfront/downtown backdrop)
- **Team cards**: Individual professional headshots
- **Area cards**: Neighborhood photography

## Design Notes
- **Fonts**: Playfair Display (headings) + DM Sans (body) via Google Fonts
- **Colors**: Ocean teal + coral accent + warm sand neutrals — Tampa coastal without being cliché
- **Responsive**: Mobile-first breakpoints at 640px and 1024px
- **Animations**: Scroll-triggered fade-up via IntersectionObserver

## Customization
- Update contact info (phone/email) in the CTA and footer sections
- Add real testimonials to replace/extend the existing ones
- Swap placeholder colors in `.area-card` for real neighborhood photos
- Add Google Analytics or other tracking as needed

---
Built by [HireLoki](https://hireloki.com) — AI-powered growth marketing.
