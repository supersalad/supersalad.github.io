# Issue #32: Introduce Sol, personal AI assistant, on both contact pages

Issue: https://github.com/supersalad/supersalad.github.io/issues/32
Branch: agent/32-sol-assistant-contact

## Goal
Add a short section introducing Sol, Andreas's personal AI assistant, to the Swedish and English contact pages: the copy from the issue, a clickable `mailto:` link to sol@folkessontech.com and a small circular face portrait of Sol. Keep all existing contact options.

## Context
- Pages: `contact.md` (Swedish, `/contact/`) and `en/contact.md` (English, `/en/contact/`). Both use `layout: page` and list Mail/Email, Telefon/Phone and LinkedIn as `###` sections.
- Styles: `assets/stylesheets/main.scss` (custom rules after the theme imports). Theme: `mmistakes/jekyll-theme-basically-basic@1.4.5`.
- Existing image conventions: `assets/images/*.webp` (e.g. `headshot_circle.webp`, 4 KB, used as the site logo).
- Portrait source: the image in the issue comment by `supersalad` (2026-11-30): `https://github.com/user-attachments/assets/725e4a76-910b-4c8d-bdbb-86703f646104` (PNG, 1313x1198, alt `sol_face`). The URL redirects to a signed `github-production-user-asset-6210df.s3.amazonaws.com` URL, which may not be on the session's network allowlist. If the download fails, request network access for that host; if it still cannot be fetched, add `agent-blocked` and ask on the issue instead of using any other image.
- Both languages are affected.
- Copy (use verbatim, from the issue body):
  - Swedish: "Du kan också kontakta min personliga AI-assistent, Sol, på sol@folkessontech.com. Hon hjälper dig gärna med frågor om mina tjänster och möjliga samarbeten."
  - English: "Alternatively, you can contact my personal AI assistant, Sol, at sol@folkessontech.com. She'll be happy to help with questions about my services and potential collaborations."
- Decisions made by the Coordinator:
  - Placement: at the end of each page, after the LinkedIn section, since the copy reads as an additional alternative. No new heading.
  - Asset: one square WebP, `assets/images/sol_circle.webp`, 192x192 px (2x for a 96 px display size), cropped to the face, made circular with CSS (`border-radius: 50%`).
  - Alt text: Swedish "Porträtt av Sol, min personliga AI-assistent"; English "Portrait of Sol, my personal AI assistant".

## Acceptance criteria
- [x] `assets/images/sol_circle.webp` exists, is 192x192 px, is at most 30 KB, and is derived from the issue attachment (square crop showing only Sol's face).
- [x] No other new image files are added; both pages reference the same `/assets/images/sol_circle.webp`.
- [x] `contact.md` contains the Swedish copy verbatim and `en/contact.md` contains the English copy verbatim, each with `sol@folkessontech.com` as a link to `mailto:sol@folkessontech.com`.
- [x] Each page's `<img>` for Sol has the localized alt text above, explicit `width="96" height="96"` (or equivalent CSS size) and `loading="lazy"`.
- [x] The portrait renders as a circle next to the copy (image left, text right) via a single reusable CSS class added to `assets/stylesheets/main.scss`; on narrow screens (~375px) the layout has no horizontal overflow and the text stays readable.
- [x] Existing content is unchanged: front matter (`layout`, `title`, `lang`, `cta`), intro text, Mail/Email, Telefon/Phone and LinkedIn sections (`git diff origin/main -- contact.md en/contact.md` shows only added lines).
- [x] No changes outside `contact.md`, `en/contact.md`, `assets/stylesheets/main.scss`, `assets/images/sol_circle.webp` and this task file.
- [x] `bundle exec jekyll build --strict_front_matter` succeeds and `htmlproofer _site --disable-external --no-enforce-https` passes, the same checks CI runs.
- [x] Both contact pages are checked in a browser at desktop (~1280px) and mobile (~375px) widths; result recorded in the Log.

## Plan
- [x] Download the portrait from the issue attachment URL. Crop to a square around the face, resize to 192x192 and save as WebP (e.g. Pillow or `cwebp`, quality ~80). Commit as `assets/images/sol_circle.webp`.
- [x] Add a small CSS block to `assets/stylesheets/main.scss`, e.g. `.assistant-intro { display: flex; align-items: center; gap: 1em; }` and `.assistant-intro img { width: 96px; height: 96px; border-radius: 50%; object-fit: cover; flex-shrink: 0; }`. Keep the look consistent with the theme (no custom colors or borders needed).
- [x] Append the Sol block to the end of `contact.md` as HTML (kramdown does not parse Markdown inside HTML blocks, so write the link as `<a href="mailto:sol@folkessontech.com">`), with the Swedish copy and alt text.
- [x] Do the same in `en/contact.md` with the English copy and alt text.
- [x] Build, run html-proofer, and check both pages at desktop and mobile widths.

## Out of scope
- Changing existing contact details, the intro text, front matter, navigation (`_data/theme.yml`), the masthead CTA or any other page.
- Re-adding the contact form or changing `_includes/contact-form.html`.
- Adding Sol to the CV, home or service pages, or to `_config.yml` author data.

## Status
state: in-review   <!-- ready-for-dev | in-progress | in-review | approved | blocked -->

## Log
- 2026-11-30 coordinator: task created
- 2026-11-30 developer: started
- 2026-11-30 developer: added .assistant-intro CSS (done before the image step while waiting for network access to the attachment host)
- 2026-11-30 developer: added Sol block to contact.md
- 2026-11-30 developer: added Sol block to en/contact.md
- 2026-11-30 developer: added assets/images/sol_circle.webp (192x192, 4.5 KB, square face crop of the issue attachment, WebP q80)
- 2026-11-30 developer: jekyll build --strict_front_matter OK; htmlproofer _site --disable-external --no-enforce-https passed (local html-proofer 4.4, Ruby 3.0 here; CI uses 5.x). Headless Chrome screenshots of /contact/ and /en/contact/ at 1280px and 375px: circular portrait left of text, no horizontal overflow, text readable.
- 2026-11-30 developer: opened PR #33
