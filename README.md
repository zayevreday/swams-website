# Smart II Wise Advisement & Mentoring Services (SWAMS) website

Consulting site for SWAMS: databases, curriculum building, tutoring program implementation, website building and special event planning for nonprofits, churches, charter schools, towns and recreation centers.

Built the same way as zelalphas.org: plain HTML and CSS, no build step, published by GitHub Pages from the `main` branch, root folder.

## Structure

```
index.html                 One-page site: hero, who we serve, services, how it works, work, story, founder, contact
assets/swams-wordmark*.png Original 2019 wordmark (dark and light versions)
assets/swams-tree.png      Golden tree with the Nyansapo wisdom knot
assets/founder-portrait.webp Web copy of the approved headshot (Meet the founder only) (originals stay in Google Drive)
robots.txt, .nojekyll      Search engines; tells Pages to serve files as-is
```

Services, audiences, process steps and the timeline are arrays near the bottom of index.html. Edit the text there.

## Design rules

- Colors: Wisdom Gold #E5AC32 (hero and contact bands use #D4A037 to match the photo wall), Executive Black #141414, Warm Ivory #F7F4ED, White, Warm Gray #5F5B54.
- Type: Source Serif 4 (headings), Inter (body), Cinzel only in the footer name.
- Never invent clients, testimonials, results or contact details. Case studies go up only with the client's written permission.
- Not a fraternity site. No Greek letters, colors or symbols.

## Launch steps

1. Create the repository in the SWAMS business GitHub account (not a chapter account).
2. Upload these files to `main`. Settings > Pages > Deploy from a branch > `main` / root.
3. Buy the domain, add a `CNAME` file containing it, and point DNS at GitHub Pages.
4. Replace the contact placeholder with the booking link and business email, and remove the "Pre-launch draft" bar.

## Ownership

This repository belongs to the business, not to any client or organization account.
