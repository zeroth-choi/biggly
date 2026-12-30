---
name: mobile-link-page
description: >-
  Builds and styles vertical link cards for a mobile-first link-in-bio page
  with pastel SVG icons, white floating-card shadows, and privacy-friendly
  link metadata. Use this skill when adding, updating, or styling link cards.
---

# Mobile Link Cards

Follow these conventions when creating or updating vertical link cards (`<a class="link-card">`) in `index.html`, `styles.css`, and `assets/`.

## 1. Card Structure (`index.html`)

Place `<a class="link-card">` items vertically inside `<section class="links-section">`. Each card contains:
- Representative thumbnail (`img.link-thumb`, `58x58`, `assets/link-*.svg`)
- Body (`div.link-body`):
  - Title (`span.link-title`)
  - Description (`span.link-desc`)
  - Metadata (`span.link-meta`) with a pill badge (`span.meta-badge`) and a short action label (e.g., `메일 보내기`, `아티클 보기`, `저장소 보기`)
- Right chevron (`svg.link-arrow`)

## 2. Link & Privacy Conventions

- **Hide raw addresses in visible text**: Keep the destination URL in `href`, and show only a concise action label in `.link-meta` instead of raw URLs or email addresses.
- **Email links**: Prefer Gmail web compose (`https://mail.google.com/mail/?view=cm&to=<email>`) with `target="_blank" rel="noopener noreferrer"` so clicking works on both PC (even without a local mail client) and mobile.
- **Pending URLs**: Use `#<name>-placeholder` with `data-placeholder` until real URLs are provided.

## 3. Card Styling (`styles.css`) & Icons (`assets/`)

- **Floating white card**: `#ffffff` background, `border-radius: 22px`, subtle warm border (`rgba(214, 198, 178, 0.55)`), layered warm drop shadows (`rgba(120, 90, 60, 0.08)` / `0.05`), and `-2px` hover lift.
- **Readable text**: Use high-contrast warm charcoal (`#292524`, `#57534e`, `#78716c`) with pastel pill badges (`#fff0e5` / `#c25929`).
- **Pastel SVG icons**: Use `112x112` SVGs (`rx="28"`) with soft pastel backgrounds (`#E0F2FE`/`#BAE6FD`, `#FCE7F3`/`#FDE68A`, `#DCFCE7`/`#A7F3D0`).
