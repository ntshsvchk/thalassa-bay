# Thalassa Bay — Project Handoff

Single-page portfolio case for a fictional 5-star coastal eco-luxury hotel. Static site, no build step, no framework — one `index.html` plus a `fonts/` folder and a few root files.

---

## 1. File structure (what to actually deploy)

```
thalassa-bay/
├── index.html          ← the entire site (HTML + CSS in <style> + JS in <script>)
├── favicon.svg          ← brand monogram favicon (already wired in <head>)
├── robots.txt
├── sitemap.xml
└── fonts/
    ├── fraunces-latin-300-normal.woff2
    ├── fraunces-latin-300-italic.woff2
    ├── fraunces-latin-400-normal.woff2
    ├── fraunces-latin-400-italic.woff2
    ├── fraunces-latin-500-normal.woff2
    ├── hanken-grotesk-latin-400-normal.woff2
    ├── hanken-grotesk-latin-500-normal.woff2
    └── hanken-grotesk-latin-600-normal.woff2
```

**Critical:** the `fonts/` subfolder must sit next to `index.html` (relative paths like `url('fonts/fraunces-latin-300-normal.woff2')` are used in the `@font-face` CSS). If fonts don't load, check this folder made it into the deploy.

Other files in the working folder (`thalassa-bay-home.html`, `-final.html`, `-audited.html`, `work.html`, `thalassa-bay-case.md`, `thalassa-bay-structure.md`) are **iteration history / planning docs**, not part of the live site. Only the 4 items + `fonts/` above matter for deployment. Safe to ignore or delete the rest.

---

## 2. Current live deployments

- **Netlify:** `https://thalassabay.netlify.app` — was live but may be running an OLDER version (before font self-hosting + video compression passes). Confirm before treating it as source of truth.
- **Vercel:** `https://thalassa-bay-hotel.vercel.app` — deployed via a GitHub repo (`ntshsvchk/thalassa-bay`), confirmed live and confirmed (via direct fetch) to be running the latest video-compression pass. **Font self-hosting change (this session's last edit) has NOT been deployed anywhere yet** — it only exists in the files in this output folder.

⚠️ **Domain placeholder still in the code:** `index.html` currently has `https://thalassabay.netlify.app/` hardcoded in `og:url`, `<link rel="canonical">`, and the JSON-LD `url` field. If the final domain is Vercel's or a custom domain, these 3 spots need updating (search for `thalassabay.netlify.app` in the file).

---

## 3. Concept / brand (for context)

- **Name:** Thalassa Bay — 5★ coastal eco-luxury sanctuary, fictional, built into cliffs on a Mediterranean/Aegean coast.
- **Positioning (3 pillars):** (1) built into the cliff, not placed on it — privacy is part of the pitch; (2) made of local natural materials; (3) partner to the reef — a % of every stay funds coral restoration.
- **4 suites** (not 6 — this was corrected mid-project, double-check no stray "six" references remain in visible text if content changes): Cliffside Room, Horizon Suite, Grotto Room, The Point.
- **Palette:** warm limewash white (`--limewash #F4EFE5`), paper (`--paper #FBF8F1`), ink (`--ink #3A342B`), aqua accent (`--accent #4E9A94`), forest/stone dark (`--forest #39322A`).
- **Fonts:** Fraunces (display/serif headings) + Hanken Grotesk (body). Now self-hosted (see §5).
- **Full copy + concept doc:** `thalassa-bay-case.md`. **Full page-by-page site structure for future pages** (Rooms, Dining, Spa, Experiences, Sanctuary, Gallery, Contact as separate pages, if ever split out of the single-pager): `thalassa-bay-structure.md`.

---

## 4. Page sections (in order, single-page, anchor-linked)

| Anchor | Section | Notes |
|---|---|---|
| — | Hero | Cloudinary hero video (cave pool), deferred autoplay (see §6) |
| — | Statement | "More than a stay..." — intentionally shortened/smaller per user request |
| `#philosophy` | Philosophy | Arch-masked photo (stone bathtub in cave) + copy |
| `#about` | About / Our Story | Animated word-reveal headline "Luxury that doesn't fight nature — it grows out of it." + 3 numbered pillars (privacy line added to pillar 01) |
| `#grove` | Sanctuary Project | Dark stone immersive block, count-up stats (12 ha reef / 10 yrs / 84% solar / 0 plastic) + highlighted "This year, thanks to our guests" panel (2,400 coral fragments / 1.8t plastic / 6 species) — all numbers count up on scroll via `data-count` |
| `#suites` | Rooms & Villas | 4-photo staggered collage, Ken Burns zoom on each, real Cloudinary images |
| `#spa` | Thalassa Spa | Arch-photo (now a waterfall **video** cinemagraph, not a photo) + procedure list |
| `#dining` | Dining | 3 venue cards (Salt / Grove / The Tide Bar), each with real photo |
| `#experiences` | Experiences | Reduced from a 5-item carousel down to ONE feature: "Dive with our marine biologists" — arch-masked, vertical video (diving footage) |
| `#reserve` | Reserve band | CTA + photo |
| Footer | — | Contact block (email/phone/location placeholders — **still fake, see §8**), Privacy/Sustainability Charter popups, newsletter field |

Nav order (desktop + mobile + footer, all three kept in sync): **About → Sanctuary → Rooms → Spa → Dining → Experiences**.

---

## 5. Fonts — self-hosted (just changed, not yet deployed)

Google Fonts `<link>` (external, render-blocking) was **replaced** with local `@font-face` rules pointing at `fonts/*.woff2`. This was done specifically to kill a "~510ms render-blocking request" flagged by PageSpeed.

If you need to regenerate/add weights: the files came from npm packages `@fontsource/fraunces` and `@fontsource/hanken-grotesk` (`node_modules/@fontsource/*/files/*-latin-*-*.woff2`). Only latin subset, only the weights actually used (Fraunces 300/400/500 + italics on 300/400; Hanken Grotesk 400/500/600) were kept, to stay small (~156KB total).

**Not yet verified live** — this is the one change still untested in production. First thing to check after deploying: fonts actually render (not falling back to system serif/sans), and PageSpeed no longer flags a render-blocking font request.

---

## 6. Video handling (the main performance lever)

Three Cloudinary-hosted videos, all originally `.mov`, all converted to compressed `.mp4` via Cloudinary URL transforms (no local re-encoding needed — Cloudinary transforms on the fly):

| Video | Transform used | Behavior |
|---|---|---|
| Hero (cave pool dolly-in) | `f_mp4,vc_h264,q_auto:eco,w_1280,c_limit` | **Deferred**: no `autoplay` attribute, `preload="none"`. JS waits for `window.load` + 500ms, then sets `preload='auto'` and calls `.play()`. Poster image (also Cloudinary, `q_auto:eco,f_auto,w_1200,c_limit`) covers the LCP paint instantly. |
| Spa waterfall (cinemagraph-style, only the water moves) | `f_mp4,vc_h264,q_auto:eco,w_900,c_limit` | `preload="none"`, plays only when scrolled into view (IntersectionObserver, `threshold:.25`) |
| Experiences diving footage (vertical, from phone) | `f_mp4,vc_h264,q_auto:eco,w_720,c_limit` | Same as spa — `preload="none"` + in-view play/pause |

**Why this matters:** originally Performance score was 32 (all three videos preloading + autoplaying at once, ~15MB diving video alone). Sequence of fixes that got it to 87:
1. `preload="none"` on below-fold videos (spa, diving) — biggest single jump (32→41ish)
2. Deferred hero video (plays only after full page load, not blocking LCP) — jumped to 87
3. `q_auto:eco` + width caps on all 3 videos (smaller transferred bytes)
4. Poster/first-frame images also compressed (`q_auto:eco`, capped width)

**87/94/100/100 (Performance/Accessibility/Best Practices/SEO, Desktop) is the current ceiling reached through these techniques alone.** Further gains would require either (a) shorter/smaller source videos re-exported before upload, or (b) accepting the self-hosted fonts change closes the remaining ~510ms render-blocking gap — untested, see §5.

**IMPORTANT gotcha already hit once:** an earlier attempt to compress the diving video with `q_auto:eco,h_720,c_limit` caused it to **stop playing** (Cloudinary likely still generating that transform variant, or the combo broke something) — reverted to the safer transform shown above. **If touching these transform strings again, verify playback live before considering it done** — a video that shows only a poster and never plays is a regression, not an optimization.

All three videos use a single shared `IntersectionObserver` (class selectors `.spa-vid`, `.exp-vid` — hero is handled separately via the deferred-load logic, not this observer). See the script block near the end of `<body>`.

---

## 7. Interactive features already built

- **Contact modal** (`#contactModal`) — Name + Phone form, photo alongside (Cloudinary `samples/waves.png`), opens from **every CTA button on the site** (`.btn`, `.book-pill`, `.mm-book`, `.venue`, `.exp-feature` — wired via a shared selector in the modal-open script). Submission currently just shows a "thank you" message client-side and closes — **it does not send anywhere** (see §8, this is the top blocker before a real launch).
- **Info modal** (`#infoModal`) — reused for both "Privacy" and "Sustainability Charter" footer links, content switched via `data-doc="privacy"` / `data-doc="charter"` attribute, text stored in a JS object (`docs = {...}`) inside the script block. Placeholder legal/charter copy, clearly marked as such in the text itself.
- **Mobile menu** — full-screen overlay, hamburger toggle, closes on link click / Escape / backdrop.
- **Header scroll state** — transparent over hero, becomes a blurred light bar with dark text after 80px scroll.
- **Ken Burns** on several photos (arch, suite collage, reserve) — slow scale animation, `prefers-reduced-motion` respected throughout.
- **Count-up numbers** — any element with `data-count` animates from 0 on scroll-into-view (used for Sanctuary stats).
- **Reveal-on-scroll** — `.reveal` class + shared `IntersectionObserver`, staggered by index.

---

## 8. Known gaps / what still needs doing (roughly priority order)

🔴 **Before treating this as production-ready:**
1. **Contact form doesn't submit anywhere.** Needs a real backend — Formspree, a webhook, email API, whatever. Currently pure front-end theatre.
2. **Fake contact info** — `stay@thalassabay.com`, `+30 694 000 0000`, "Private cape, South Aegean coast" are placeholders (also baked into JSON-LD). Replace everywhere (footer + `<script type="application/ld+json">` in `<head>`).
3. **Domain placeholder** — `https://thalassabay.netlify.app/` hardcoded in 3 spots (canonical, og:url, JSON-LD `url`). Update once final domain/host is decided.
4. **Fonts change not yet deployed/verified** (§5) — deploy with the `fonts/` folder and re-check PageSpeed + visual rendering.

🟡 **Nice to have:**
5. `favicon.ico` + `apple-touch-icon.png` (180×180) don't exist yet — only `favicon.svg` does. Modern browsers are fine; old browsers / iOS home-screen icon will fall back to nothing. Generate from `favicon.svg` (e.g. realfavicongenerator.net) and drop into the root.
6. GA4 / Meta Pixel are just HTML comments (`<!-- GA4: insert here -->` etc.) — no real tracking wired.
7. Real Privacy Policy / Sustainability Charter copy (current text is intentionally-labeled placeholder).
8. Gallery, standalone Contact page, and other pages sketched in `thalassa-bay-structure.md` were never built — everything currently lives in the single `index.html`. If the case study needs those as separate pages later, that doc has the block-by-block plan already.

🟢 **Cosmetic / optional:**
9. Could still shave more off Performance by re-exporting the source videos smaller *before* upload (shorter loops, lower native resolution) rather than relying only on Cloudinary transforms.
10. `thalassa-bay-home-final.html` was kept in sync with `index.html` through most of the session as a duplicate/backup — **it was NOT updated with the font self-hosting change**. Don't treat it as current; `index.html` is the only up-to-date file.

---

## 9. Design system quick-reference (for consistent future edits)

- CSS custom properties defined once at `:root` — reuse `var(--accent)`, `var(--ink-soft)`, `var(--f-display)` etc. rather than hardcoding.
- Signature visual motifs already established, reuse for any new section: **arch-shaped photo mask** (`.arch` class, `border-radius: 50% 50% 10px 10px / 30% 30% 3% 3%`), **vertical rotated captions** (`.vlabel`), **staggered-height photo collage** (odd/even children offset), **dark stone immersive block** (`.grove` — forest bg + light text + count-up stats), **pill tags** (`.pill`), **giant serif hero headline** (`.giant`).
- All animations respect `@media (prefers-reduced-motion: reduce)` — keep this pattern for anything new.
- Mobile breakpoints: 1024px (tablet), 900px (nav → hamburger), 640px (phone), 400px (small phone) — check all four when touching layout.

---

## 10. Suggested first steps in Claude Code

1. Confirm the `fonts/` folder is actually present alongside `index.html` in whatever repo/folder gets deployed next.
2. Deploy, then hard-refresh and view-source to confirm `@font-face` URLs resolve (Network tab, no 404s on the 8 `.woff2` files).
3. Re-run PageSpeed (mobile + desktop) to confirm the render-blocking font request is gone and see if the score moved past 87.
4. Tackle 🔴 items in §8 before calling this launch-ready.
