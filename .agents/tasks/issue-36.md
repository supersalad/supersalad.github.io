# Issue #36: Replace incorrect Sol image on homepage with robot avatar

Issue: https://github.com/supersalad/supersalad.github.io/issues/36
Branch: agent/36-replace-sol-avatar

## Goal
Replace the current human-portrait image for Sol (`assets/images/sol_circle.webp`) with the approved robot avatar attached by `supersalad` in issue #36, keeping the existing circular layout and updating the alt text on both the Swedish and English contact pages.

## Context
- Sol is currently displayed on both contact pages (nowhere on `index.md` or `en/index.md`; "homepage" in the issue refers to the website):
  - `contact.md` (Swedish, `/contact/`): `<img src="/assets/images/sol_circle.webp" alt="Porträtt av Sol, min personliga AI-assistent" width="96" height="96" loading="lazy">`
  - `en/contact.md` (English, `/en/contact/`): `<img src="/assets/images/sol_circle.webp" alt="Portrait of Sol, my personal AI assistant" width="96" height="96" loading="lazy">`
- Existing asset: `assets/images/sol_circle.webp` (192x192 WebP, rendered at 96x96 px inside `.assistant-intro` in `assets/stylesheets/main.scss` with `border-radius: 50%` and `object-fit: cover`).
- Approved robot avatar source: the image in the issue #36 comment by `supersalad` (2026-12-01): `https://github.com/user-attachments/assets/ff46d832-a3c2-4b58-866a-a67ab2e23de5` (1254x1254 square, alt `sol_external`). The URL redirects to a signed `github-production-user-asset-6210df.s3.amazonaws.com` URL, which may not be on the session's network allowlist. If the download fails, request network access for that host; if it still cannot be fetched, add `agent-blocked` and ask on the issue instead of generating or substituting any other image.
- Language impact: both Swedish (`contact.md`) and English (`en/contact.md`).
- Updated alt text:
  - Swedish (`contact.md`): `Robotavatar för Sol, min personliga AI-assistent`
  - English (`en/contact.md`): `Robot avatar of Sol, my personal AI assistant`

## Acceptance criteria
- [x] `assets/images/sol_circle.webp` is replaced with a 192x192 px WebP (at most 30 KB) derived from `https://github.com/user-attachments/assets/ff46d832-a3c2-4b58-866a-a67ab2e23de5`, centered so the robot avatar frames cleanly inside the circular crop.
- [x] No other image files are added or modified; both `contact.md` and `en/contact.md` continue to reference `/assets/images/sol_circle.webp` with `width="96" height="96" loading="lazy"`.
- [x] `contact.md` updates only the Sol `<img>` `alt` attribute to `Robotavatar för Sol, min personliga AI-assistent`; `en/contact.md` updates only the Sol `<img>` `alt` attribute to `Robot avatar of Sol, my personal AI assistant`.
- [x] Layout and styling in `assets/stylesheets/main.scss` and all surrounding copy, links, and front matter on `contact.md` and `en/contact.md` remain unchanged.
- [x] No changes outside `assets/images/sol_circle.webp`, `contact.md`, `en/contact.md`, and this task file.
- [x] `bundle exec jekyll build --strict_front_matter` succeeds and `htmlproofer _site --disable-external --no-enforce-https` passes.
- [x] Both `/contact/` and `/en/contact/` are checked in a browser at desktop (~1280px) and mobile (~375px) widths to verify the robot avatar renders cleanly in the circular frame; result recorded in the Log.

## Plan
- [x] Download the approved robot avatar from `https://github.com/user-attachments/assets/ff46d832-a3c2-4b58-866a-a67ab2e23de5`, inspect its framing, resize (and crop only if needed for circular framing) to 192x192 px, and save as WebP (quality ~80) overwriting `assets/images/sol_circle.webp`.
- [x] Update the `alt` attribute of the Sol `<img>` in `contact.md` to `Robotavatar för Sol, min personliga AI-assistent`.
- [x] Update the `alt` attribute of the Sol `<img>` in `en/contact.md` to `Robot avatar of Sol, my personal AI assistant`.
- [x] Run `bundle exec jekyll build --strict_front_matter` and `htmlproofer _site --disable-external --no-enforce-https`, and visually check `/contact/` and `/en/contact/` at desktop and mobile widths.

## Out of scope
- Adding Sol to `index.md`, `en/index.md`, service pages, CV, or `_config.yml`.
- Modifying `assets/stylesheets/main.scss` or changing the circular 96x96 layout.
- Changing any copy, email links, or front matter on `contact.md` or `en/contact.md`.
- Generating a new image or adding duplicate image assets.

## Status
state: in-review   <!-- ready-for-dev | in-progress | in-review | approved | blocked -->

## Log
- 2026-12-01 coordinator: task created
- 2026-12-01 dev: started work
- 2026-12-01 dev: updated Sol alt text in contact.md (done before the image step while waiting for network access to the attachment host)
- 2026-12-01 dev: updated Sol alt text in en/contact.md
- 2026-12-01 dev: blocked — the approved avatar (github.com/user-attachments/... → github-production-user-asset-6210df.s3.amazonaws.com) cannot be downloaded: host not on the session network allowlist; access was requested but not granted. Image step, verification and PR are pending. Alt text changes are done.
- 2026-12-01 dev: network access granted; downloaded the approved avatar (1254x1254 PNG, robot already centered in a circle), trimmed 24 px per side to drop the white corner fringe, resized to 192x192 and saved as WebP q80 over assets/images/sol_circle.webp (4.5 KB)
- 2026-12-01 dev: verified — `bundle exec jekyll build --strict_front_matter` OK; `htmlproofer _site --disable-external --no-enforce-https` OK (locally html-proofer 4.4, since 5.x needs Ruby >= 3.1; CI runs 5.x); /contact/ and /en/contact/ checked in headless Chrome at 1280px and 375px: robot avatar renders centered and clean in the 96px circle, no white fringe, alt texts correct
- 2026-12-01 dev: opened PR #37
