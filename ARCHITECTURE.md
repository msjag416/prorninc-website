# ProRN Inc. Website: How It Works

## Hosting
Plain static files served by GitHub Pages at prorninc.com (set by the `CNAME` file).
Pushing to the `main` branch updates the live site. GitHub runs no build; the one compiled
file (`assets/css/site.css`) is built by hand and committed (see below).

## Pages
- `index.html` — the main one-page site (story, forecast, budget, solutions, proposals, contact).
- `media/index.html` — media page (prorninc.com/media).
- `resume/index.html` — resume page (prorninc.com/resume).
- `legal/index.html` — legal nurse consulting page for lawyers (prorninc.com/legal). See "Legal page" below.
- `sitemap.xml` (lists /, /media/, /legal/; add a line when you add a page. /resume/ is left out on purpose and carries a noindex tag so it stays out of search results), `robots.txt` (points Google to the sitemap), `BingSiteAuth.xml` — search engine files.

## Libraries (self-hosted on index.html since Nov 3, 2026; no outside requests)
- `assets/css/site.css` — Tailwind CSS 3.4.17, compiled and minified. It only contains the
  classes `index.html` uses, plus the @font-face rules for the fonts below.
  **If you add a Tailwind class that the page didn't use before, rebuild it** from the repo folder:
  `npx tailwindcss@3.4.17 -c src/tailwind.config.js -i src/tailwind-input.css -o assets/css/site.css --minify`
  (source files: `src/tailwind-input.css`, `src/tailwind.config.js`).
- `assets/fonts/` — Inter (variable, body text) and Stack Sans Headline 400–700 (headings), from Fontsource.
- `assets/fontawesome/` — Font Awesome Free 6.4.0 (CSS + woff2 fonts). Loaded before site.css on purpose,
  so Tailwind's line heights win, as they did before.
- `assets/js/lucide.min.js` — Lucide icons 1.67.0. Note: Lucide has no brand logos, so the footer
  LinkedIn icon uses Font Awesome (`fa-brands fa-linkedin`).
- `/media` and `/resume` use the same self-hosted fonts (from `../assets/fonts/`). `/resume` also uses the self-hosted Font Awesome; it still loads Tailwind from its CDN.

## Accessibility notes
- The moving hero word is hidden from screen readers; a hidden full sentence
  ("We have the staffing, funding, and nursing ideas.") is read instead.
- The two wide tables sit in focusable, labeled regions so keyboard users can scroll them.

## Look and feel ("Policy report" redesign, Dec 2026)
Replaced the dark + neon look on all three pages (home Dec 2; `/media` and `/resume` matched the same day).
All theme styling lives in the `<style>` block in the `<head>` of `index.html`.
- **Theme layer:** recolors the existing Tailwind classes into a crisp white page (`--bg: #f7f8fa`),
  ink-navy text (`--ink: #0e1a2b`) and one alarm-red accent (`--accent: #d7263d`). Colors are set once in `:root`.
- **Dark panels:** any `bg-slate-900`, `bg-slate-800` or `bg-blue-900` box (and the footer) becomes ink navy.
  It works by switching the color variables inside that box, so the text in it turns light by itself.
- **Three text sizes below the hero:** `--text-heading` (all h2s and big numbers), `--text-body`, `--text-sm`.
  h3/h4 use body size in the headline font and bold. Old Tailwind sizes (text-lg, text-2xl, text-xs...) are mapped
  onto these three, and `uppercase` is turned off, so labels show in sentence case.
- **Open report layout:** single-column articles (Forecast stories, proposal sections) have a thick top rule and no box.
- **Nav** (`#site-nav`, `.site-nav`): see-through over the hero, white with a thin line once you scroll
  (script adds `.scrolled`). Plain text links, red Contact button. Below 1024px it switches to the menu button, which shows an X while the menu is open. The phone menu closes when a link is tapped, when the page scrolls, on a tap outside it, or on Escape.
- **Hero** (`.hero`): headline "I Had the Solutions. They Had No Budget." plus one line and one button.
  The ICU monitor line (`svg.ecg`) draws across once, then goes flat in red. "Reduce motion" shows it still.
- **Key numbers band** (`.numbers`, right under the hero): $10.7B, 7,263, 700+ with sources.
- **Solutions** (`#solutions`): the two proposals side by side (`.solutions-split`). The old spinning 3D card ring was removed.
- **Scroll reveal:** sections fade up as they come into view (only when JavaScript runs).
- Removed on purpose: small ALL CAPS labels above headings, colored pill menu links, the scroll progress bar,
  the "We have the ___ ideas" moving word, and "01 / 02" numbering. Please don't add them back.

## Contact form
Posts to Web3Forms (`api.web3forms.com/submit`) using the access key in the form.
The script at the bottom of `index.html` shows the success or error message.

## Page sections added Nov 3, 2026
- **Start here band** (`#start-here`, right under the hero): three action cards.
  Two link to the full proposals on the page (`#pool-implementation`, `#proposal-start`);
  the neon one links journalists to the media page request form (`/media/#contact`).
  Below them, "The 10-Second Version": a three-point executive summary.
- **Forecast data cards** (`.metrics` at the top of `#forecast`): six big-number cards.
  Each has the number, a label, and a short source line. Edit the text directly.
- **Budget tracker** (`#budget-tracker` inside `#budget-2026`): dated updates, newest first.
  To add an update: copy one `<li class="t-item">` block, paste it at the top of the list,
  change the date, title, text, and source link, then change the "Last updated" date.
  Only add entries with a real, linked source.
- **Bill 19 section** (`#bill-19`, added Dec 2, 2026, between the budget section and About): the defeated
  nurse-to-patient ratio bill, with the ratio table, what ONA says happened at Queen's Park, and the tie to the float pool.
  Blocks use `.bill-block` (thick top rule, no box). The budget tracker's Nov 26 entry links to it. A matching FAQ
  question was added to the hidden search data. All facts link to the Legislature's bill and vote pages and to ONA.
- **Media callout** (`.media-callout` in "Who Is Behind This"): sends journalists to `/media/#contact`.

## Media page theme (Nov 3, 2026)
`media/index.html` keeps its own layout and CSS but now matches the main site's dark + neon look.
- Colors are set in the `:root` block at the top of its `<style>`. The old variable names were kept
  (`--teal` now holds the neon green `#c8ff2e`, `--navy` is the dark background, `--card` is the card color),
  so nothing else in the page had to change.
- Fonts: Inter and Stack Sans Headline, loaded from `../assets/fonts/` (no Google Fonts).
- The block marked `MAIN-SITE LOOK` at the end of its `<style>` adds the big headings, glassy nav,
  neon Contact button, rounded cards, and the neon scroll progress bar (`#scroll-progress`).

## Media page press kit (Nov 3, 2026)
Built for Qwoted journalists. Sections on `media/index.html`, top to bottom:
- **Deadline banner** (`.deadline-banner`, top of the hero): availability and "replies within 24 hours".
- **Fast Facts** (`.fast-facts`, under the hero): location, formats, reply time, clinical and policy focus.
- **Commentary Beats** (`#expertise`): the four beats from the press sheet.
- **Press Soundbites** (`#soundbites`): three quotes, each with a Copy Quote button.
- **Bios** (`#bio`): short and full bio, each with a Copy button. The full bio keeps
  `id="bioText"` and class `media-bio-text` (used by the search engine "speakable" data).
- Copy buttons all use one function, `copyText(id, button)`, in the script at the bottom.
- Only email and the contact form are offered (no phone number on purpose).

**Media sheet PDF:** `media/JoAnne-Andrea-Gomez-RN-Media-Sheet.pdf`, made from
`media/media-sheet.html` (hidden from search engines). If you change the bios or quotes on the page,
change them in `media-sheet.html` too, then rebuild the PDF by printing that page to PDF
(Letter size, no headers/footers) and check it is still one page.

## Story Desk in the media hero (Nov 3, 2026)
The hero on `media/index.html` is now a press-pack builder (`#story-desk`). The static topic tags and
the two hero buttons were replaced by five beat buttons (`.beat`, keyed by `data-beat`). Tapping one:
- shows the cleared quote for that beat in `#pack-quote` and the attribution line;
- rewrites the "Email JoAnne about this" link into a mailto with a subject line and a short
  fill-in-the-blanks body for that beat;
- "Copy quote + attribution" puts the quote and attribution on the clipboard;
- "Use the request form instead" jumps to `#contact` with the Topic and Inquiry Type already filled in.
The quotes, topics and subject lines live in the `BEATS` object in the page script. To change a quote,
edit it there (the Soundbites section further down has its own copy of the three original quotes).
Styles are in the `STORY DESK` block at the end of the `<style>`. On phones the beats go two across and
the buttons stack full width. People with "reduce motion" on get no swap animation.

## Media page mobile menu (Nov 3, 2026)
The hamburger (`#nav-toggle`) opens `#nav-links`. The menu closes when a link is tapped, when you tap
anywhere outside it, or on Escape (script near the top of the page's `<script>`).

## Media page SEO notes (Nov 3, 2026)
- Hero photo loads `hero.webp` with `hero.jpg` as the fallback and as the download/share image. Since Dec 14 it is the white-background headshot that matches the legal page, made from her high-res JAG_headshot2.png (1000 x 1000). If you replace the headshot, replace both files.
- The hidden "Person" data uses job title "Registered Nurse" and lists Medium, LinkedIn, Instagram, the two books and prorninc.com under `sameAs`.
- The H1 is the name plus a smaller second line, "Toronto ICU Nurse & Expert Source" (`.h1-sub`).
- **More From JoAnne** (`#hear`, between Credentials and Published, Nov 3, 2026): three cards linking to the
  Burnout to Balance podcast on Spotify and Apple Podcasts and the Amazon Author Page. When JoAnne gets
  quoted or interviewed by an outlet, add a card here (copy a `.work-card`) and consider renaming the section
  "As Featured In". The hidden Person data lists the author page and the Spotify show instead of the two book pages.

## Resume page theme (Nov 4, 2026)
`resume/index.html` now matches the main site's dark + neon look. The page markup and text stayed the same.
- The Tailwind colour names in its `tailwind.config` script were kept but now hold the new colours
  (`corporateNavy` = dark background `#0a0b0d`, `accentTeal` and `corporateBlue` = neon `#c8ff2e`).
- Fonts: Inter (body) and Stack Sans Headline (headings), from `../assets/fonts/`. Icons from `../assets/fontawesome/`.
- The `MAIN-SITE LOOK` block at the end of its `<style>` recolors white/gray/teal classes, rounds the cards,
  styles the neon buttons and form, and adds the neon scroll progress bar (`#scroll-progress`).
- Hero (`.resume-hero`): big name, then a moving line "27 ICU years, now in ___" (`#k-word`) that cycles
  medical writing, AI training, clinical research. Words live in the `words` list in the page script.
  Screen readers get one hidden full sentence instead. "Reduce motion" turns the movement off.
- The "JAG" logo in the nav now links back to the ProRN Inc. home page.

## Voice and search setup (Dec 2, 2026)
- **Voice:** all home page text was rewritten in JoAnne's voice (first person, plain words, contractions,
  no banned AI words, no em dashes). Facts, numbers, dates and source links didn't change. When you add text,
  keep to her banned-word list. Book, report and law titles (e.g. "A Plan to Protect Ontario") stay as they are.
- **Headline:** "I Had the Solutions. They Had No Budget to Keep Registered Nurses." (her words; keep as is).
- **Google basics in the `<head>` of `index.html`:** title (keep it 60 characters or fewer), meta description
  (140 to 156 characters), canonical, `lang="en-CA"`.
- **Link preview image:** `og-image.jpg` (1200 x 630) is used by `og:image` and `twitter:image`. If the headline
  changes, remake it (it was a screenshot of a small HTML card using the site fonts).
- **Hidden search data** (JSON-LD): WebSite, WebPage (update `dateModified` when the page changes), Organization,
  Person and FAQPage. Keep FAQ answers matching what the page says.
- **Sitemap:** change the home page `<lastmod>` in `sitemap.xml` whenever the page changes.
- `hero.jpg` in the root folder is an AI-made stock image that isn't used anywhere on the home page.

## /media and /resume matched to the Policy report look (Dec 2, 2026)
- **/media:** the block marked `POLICY REPORT LOOK (Dec 2026)` at the end of its `<style>` sets new values for the old
  colour names (`--teal` now holds the red accent, `--navy` the light page background, `--white` the ink text) and
  restyles the nav, Story Desk, cards, form and footer. The Bios section (`.section-dark`) and footer are ink navy.
  Hidden on purpose: the small ALL CAPS labels above headings, the 01-05 beat numbers, the pulsing dot and the scroll bar.
  The phone menu closes on scroll, a tap outside, a link tap or Escape, and its three lines turn into an X.
- **/resume:** its `tailwind.config` colour names now hold the light theme (`corporateNavy` = ink `#0e1a2b`,
  `accentTeal` = red `#d7263d`), and the `POLICY REPORT LOOK` block in its `<style>` recolours the Tailwind classes.
  The hero is light with one red button; badges and tags show as plain text; Contact and the footer are ink navy.
  Phone menu works like the other pages (`#menu-btn`, icon switches to an X).
- "27 years" now reads "27+ years" on both pages and in the media sheet. The media sheet PDF was rebuilt (still one page).

## Legal page (Dec 12, 2026)
`legal/index.html` is JoAnne's legal nurse consulting page, written for personal injury, medical malpractice
and defence lawyers in Ontario (not insurers).
- **Look:** same Policy report colours and fonts as the home page (the ICU monitor line that goes flat was removed on purpose, Dec 12: wrong message for a medico-legal page), but the page has its own
  hand-written CSS in its `<style>` (no Tailwind classes), so you never need to rebuild `site.css` for it.
  It links `../assets/css/site.css` only for the self-hosted fonts and the base reset.
- **Sections, top to bottom:** hero, key facts band, Services (`#services`), Case types (`#cases`),
  Who I Work With (`#lawyers`), How a Standard of Care Review Works (`#process`), Why an ICU Nurse (`#about`, ink navy), Contact (`#contact`).
- **No training claims:** the page doesn't claim a legal nurse consultant course, certification, LNCAC membership,
  expert witness work or past legal cases. Add these only once they're true. Rates aren't listed (hourly, quoted per file).
  Focus (her choice, Dec 12): ICU/critical care, trauma, medical-surgical and cosmetic surgery cases (she chose to leave out ER). The page leads with the
  standard of care opinion (the scarce part); record review and timelines are presented as the first step of it. The conflict-check line covers files involving
  the clinic and surgeons she works for.
- **Contact form:** same Web3Forms access key as the home page; subject "ProRN Inc. Legal Nurse Consulting Inquiry".
  Fields: name, law firm, email, phone (optional), type of case, message (1,000 characters). A note asks lawyers
  not to send patient names or health information through the form.
- **Link preview image:** `legal/og-legal.jpg` (1200 x 630), no monitor line.
- **Experience wording (updated Dec 12):** "Registered Nurse since 1996, with about 30 years of nursing experience" (RN first registered with CNO July 26, 1996; agency ward nursing from 1996). Matches her CV, PDF profile and outreach email. Case-types heading: "Critical Care, Trauma-Neuro ICU and Post-Anesthesia Recovery Cases".
- **Headshot:** `legal/headshot.webp` with `legal/headshot.jpg` as fallback (640 x 640), in the Why an ICU Nurse section. Replace both if the photo changes.
- **Legal headshot (Dec 15):** replaced with her black-blazer portrait on a white background (square crop, 640 x 640, jpg + webp). Alt text updated to match.
- **Edits after ChatGPT's review (Dec 12):** says she's *available* to review files (no past legal work implied), ward cases framed as ICU admissions/transfers, potassium example and the books line removed, records come through the firm's own secure transfer, record review described as part of the opinion (key events, not a full chronology).
- **Search data:** WebPage + ProfessionalService JSON-LD. Update `dateModified` and the sitemap `<lastmod>` when the page changes.
- **Links to it from the home page:** "Legal" in the desktop menu, "Legal consulting" in the phone menu, a footer text link,
  a link in the About paragraph, and a "Legal Nurse Consulting" choice in the home contact form. The home nav brand
  now has `white-space: nowrap` so "ProRN Inc." stays on one line at 1024px with the extra link.
- **Facebook icon removed (Dec 14):** the Facebook icon that was added to the legal page footer on Dec 13 was taken off at her request. The footer links are back to Nursing policy, Media, LinkedIn and Email.
- Text is in JoAnne's voice and follows her banned-word list. Keep it that way when editing.
- **Media page experience (Dec 14):** "27+ years" changed to "30 years" across the media page, its structured data and the media sheet, at her request. The media sheet PDF was rebuilt with the new headshot (still one page).
- **Voice pass (Dec 14):** media page and media sheet rewritten in her voice with /joanne-voice and checked by Thurgood: all five soundbite quotes (page, Story Desk and media sheet), the credentials and books intros, podcast blurb, contact text, bios and FAQ. Degree now reads "BA in Psychology, minor in English" everywhere (it wrongly said two degrees). Canadian spelling "licence". The Copy quote button no longer adds an em dash before the attribution. Media sheet PDF rebuilt (one page).


## Resume page hidden from search (Dec 14, 2026)
JoAnne asked that /resume not show up in Google or Bing. It was taken out of `sitemap.xml` and its robots meta tag changed to `noindex, follow`. Keep it out of the sitemap and keep the noindex tag.
- **Legal page voice check (Dec 14):** full /joanne-voice check run (her Drive writing read first, Thurgood PASS). "about 30 years" became "30 years" everywhere, Med-Surg ICU time now "almost 7 years" (her own wording), two three-part sentences cut to two parts, and three lines Thurgood flagged were reworded. Her own hero sentence was left as is. dateModified and sitemap lastmod updated.
- **Legal page repeat trimmed (Dec 14):** the Case types intro no longer repeats the 12-year Trauma-Neuro ICU and "wake up from general anesthesia" lines from Why an ICU Nurse; it now names her workplaces in one sentence. "Almost 7 years" in the Medical-Surgical ICU moved into Why an ICU Nurse. Thurgood PASS.
- **Home page voice check (Dec 14):** full /joanne-voice check with Thurgood (two passes). "27+ years" became "30 years"; Trauma-Neuro ICU time corrected to 12 years (Med-Surg ICU almost 7) in the search data; Google FAQ answers rewritten with contractions and everyday words ("per person", "about", "compared with"); removed "ProRN Inc. data shows", "0300", "12-hour shift", "Uber", "guardrails", "satisfaction scores", "allocate", slogan-style closers and three-part phrasing; budget heading now "What It Paid For and What It Left Out". Facts left for her to confirm: unsourced projections (3,000 to 4,000 positions and $2B agency spending by spring 2027, closures reaching mid-size cities), the 35-of-100 vs 40-of-100 stats, and the Quebec "by 2025" agency phase-out line.
- **Home page fact check (Dec 14):** cut three unsourced predictions (3,000 to 4,000 positions and $2B agency spending by spring 2027, ER closures reaching mid-size cities) and "and Still Rising" from the agency heading, so the "every number comes from a public source" line holds. 26,000 RN gap confirmed (RNAO) and added to sources. Quebec row updated to Bill 10 (goal: end routine agency use by 2026). FAQ now labels the 40-of-100 figure as Canada-wide, 2023 (MEI); 35-of-100 is Ontario, 2022 (MEI).
- **MEI figures updated (Dec 14):** young-nurse retention now uses the MEI "Evolution of the Nursing Supply in Canada, 2026 Edition" (Oct 15, 2026): Ontario 31 nurses under 35 left per 100 who started in 2024 (40% above 2014); Canada 34 per 100 in 2024. Updated on the home page (text + FAQ data), media page (Story Desk, beat card, soundbite and its source line) and the media sheet PDF (rebuilt, one page). Old 35-of-100 (2022) and 40-of-100 (2023) figures and the old MEI link are gone.
- **Resume page voice and fact check (Dec 14):** "27+" became "30 years of nursing, 20+ in intensive care"; degrees fixed to BA Psychology with a minor in English; dates matched to her Dec 13 gold-standard resume (Toronto Western 2001-2006, 911 Nurses 2023-2025, BLS valid to 2027); "Interim Critical Care Consultant" became "Travel ICU Nurse"; video resume link (msjag416.github.io/video-resume) added under the hero summary; AI resume wording rewritten in her voice and inflated claims removed; Medium topics match her About section. Thurgood PASS. Still noindex and out of the sitemap.
- **Resume photo (Dec 14):** `resume/hero.jpg` replaced with her white-background headshot (JAG_headshot2, 800 x 800), matching /media and /legal. `resume/hero.jpeg` is an old unused file.
- **Toronto Western time (Dec 14):** she confirmed 5½ years in the Medical-Surgical ICU (July 2001 to Dec 2006, from her gold-standard resume). Legal page and home page search data now say 5½ years; the resume page shows 2001 – 2006. Use 5½ years from now on, not "almost 7".
- **Toronto Western on the resume page (Dec 14):** entry now covers 2000 – 2006: Neuro Step-Down Unit Jan 2000 to May 2001, then Medical-Surgical ICU July 2001 to Dec 2006 (from her gold-standard resume). Her "almost 7 years" means total time at Toronto Western; the ICU part is 5½ years.
- **Resume page re-angled (Dec 14):** now medical writing + legal nurse consulting only, at her request (no AI training, no clinical research). Title, meta, JSON-LD, hero, profile, Why section, skills cards (AI annotation and prompt cards became "Medical Record Review & Standard of Care Opinions" and "Explaining Medical Terms"), ProRN entry and contact all updated. Legal wording follows /legal and never implies past legal cases ("available", "I'll"). AI appears only in her Medium topics and the tools list. Thurgood PASS after fixes.
- **Clinic name removed (Dec 14):** the resume page recovery nurse entry now says "A private plastic surgery clinic in Toronto" instead of naming the clinic, matching /legal. She does not want her clinic employer named on pages that offer legal consulting.
- **Experience accuracy (Dec 14):** media page and media sheet no longer say "30 years in ICU." They now read "Registered Nurse since 1996; ICU nursing since 2001" (credentials), "over 20 years of adult critical care experience" (headline, bios, FAQ, search descriptions, structured data), and "approximately 30 years of nursing experience across hospital and private surgical settings" (beats intro). "30 years of nursing" lines stay. Media sheet header and section spacing were tightened slightly (no font size change) so the sheet stays one page; PDF rebuilt.
- **Media page toned down for law firms (Dec 14):** so lawyers vetting her as a nursing reviewer don't read the page as biased or overstated. All five quotes softened (no absolute claims, no "unsafe patient loads" line, no unsourced job-cut claim, cosmetic quote no longer implies clinics cause complications), Story Desk attribution no longer says "critical care nurse" (now "JoAnne Andrea Gomez, RN, founder of ProRN Inc."), quotes labelled personal views that don't speak for any employer, hero line "Toronto Registered Nurse & Media Source" (was "ICU Nurse & Expert Source"), full bio says "Registered Nurse" and "shared policy proposals with Ontario health leaders", credentials intro says she never talks about patients or workplace details, post-op beat says no comment on specific clinics, surgeons or patients. Same changes in media-sheet.html; sheet header now "Registered Nurse · Healthcare Policy Consultant · Published Author". PDF rebuilt (one page). Page <title> still says "Toronto ICU Nurse for Media Interviews" (left for search).
- **Agency figures corrected (Dec 14):** "$725 million in one year" now "$725 million in 2022-23" (CCPA Hollowed Out, all agency staff); "over $1.5 billion across Canada" now "about $1.5 billion projected for nursing agencies in 2023-24" (CFNU/Queen's, projection, hospitals plus long-term care). Changed in the agency soundbite, Story Desk quote, beat tab and beat card. Media sheet beat box drops the national figure (it's in the quote) so the PDF stays one page.
- **Second lawyer read (Dec 14):** removed self-labels a law firm could question: "expert" keywords and "thought leader" in the hidden keywords, "Expert quotes/source/commentary" in search text and FAQ headings. Title now "Toronto ICU-Trained Nurse for Media Interviews". Fast Facts "Clinical background: Trauma-Neuro & Med-Surg ICU; post-op recovery". Section label "Background" (was "Authority"); "Clinical Areas" (was "Specializations"); "Research Training: ICH GCP E6(R3) certificate" (was "Research Certification"; bios and FAQ say "certificate"). Dropped "Collective Agreement Compliance" and "Clinical Workflow Design" from structured data. Book blurbs no longer say "30 years ... hospital units" or "a nurse who knows what anxiety does to the body". "workplace/workforce psychology" now "workplace stress". FAQ says "about 30 years". Media sheet updated to match; PDF rebuilt (one page).
- **Nova Scotia and Medium removed (Dec 14):** her Nova Scotia registration has lapsed, so the media page and media sheet now list Ontario (CNO) only. All Medium mentions and links taken off the media page (Medium card in Writing & Books, credentials "106 articles", Medium button, footer link, bio line, structured data sameAs) and off the media sheet (bio line, footer). PDF rebuilt (one page).
- **Resume page (Dec 14):** removed the "Watch my video resume" link from the hero, at her request.
- December 15, 2026: JoAnne's photo replaced with her black-blazer portrait on a white background (square crop). /media hero.jpg/webp, /resume hero.jpg and the media sheet PDF were remade from it; alt text on /resume now says black blazer.
