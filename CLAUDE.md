# Personal website — design brief

**Status:** `index.html` is built and is the source of truth for all copy. Edit it in place; don't regenerate the page from this brief. Keep any future changes consistent with the rules below.

Personal site for Jenn: Head of Engineering at FAR AI, Cornell PhD, with past roles at IBM Research, Amazon Alexa, Spotify, and Code for America.
It is hosted on GitHub Pages. Read this brief before every design or layout change.

## Direction
Professional and editorial, not a personal "digital garden." The primary audience is candidates FAR AI is hiring; then collaborators, peers in AI safety and research, and conference organizers. The voice is warm and confident, with a light touch of personality in the copy and none in decoration.

## References (in priority order)
1. **https://mattrothenberg.com/**: the structural model.
   - Borrow: a text-first single column with no hero image; a large display headline with italic emphasis on key words (italics only, no color); a struck-through word for personality (e.g. ~~old place~~ new place); short first-person section headings; plain lists with title + year; org names as linked text rather than logos; a "Show more" toggle on long lists. (No mailto CTA: Jenn has chosen not to show her email.)
   - Don't borrow: developer stats (GitHub star counts).
2. **https://www.briewolfson.com/**: editorial devices.
   - Borrow: sections lettered (A, B, C…); italic credits/dates; a single page with anchor navigation; no buttons; a warm one-line invitation to get in touch in the footer.
   - Don't borrow: the thumbnail image grid, the side-project section, or the aphorism list.
3. **https://www.priyaparker.com/**: editorial polish.
   - Borrow: thin horizontal rules between sections; small uppercase eyebrow labels; CTAs as bold or uppercase text links; warm, direct copy with a touch of humor.
   - Don't borrow: commerce elements or a services-pitch structure.
4. **https://www.centerforcivicfutures.org/**: tone.
   - Borrow: headlines phrased as confident statements; short paragraphs; specific credibility details (named roles and organizations).
   - Don't borrow: the org-site structure (a hero with a CTA button, program cards, testimonials) or vector graphics.
5. **https://chester.how/** (minor): borrow only inline links woven into sentences. No garden framing, hobby sections, emoji, or card grids.

6. **https://amandapinsker.com/**: a typographic touch. It's also a GitHub Pages site, proof this stack can look polished.
   - Borrow: a ↗ arrow on external links and → on in-page links; footnote markers (*, †, ‡) for short asides, a scholarly touch that fits a researcher (e.g. a note on a role or a press mention); bold name, then a one-line description for any short lists.
   - Don't borrow: the hobby strikethroughs or the "little about me" personal section.
- What the references share: restraint, typography doing the visual work, and copy that makes confident statements.
- Jenn departs from the references on one point: the site is dark (see Color).
- Rejected: microsoft.ai is too visually busy. Avoid illustration-heavy layouts.

## Imagery
- Typography is the main visual element. One photo: Jenn's portrait at `images/jenn.jpg` (dark studio background, red top), shown about 150×188px to the left of the intro paragraph, cropped near the top (`object-position: center 30%`), stacked above the paragraph on mobile. Keep it in color.
- No illustrations, decorative graphics, or image grids. Never generate or imitate imagery; if a photo is missing, leave a `[TODO: photo]` placeholder.

## Existing content (migrating from Wix: jennthom.com)
The current site is out of date: it still says "Currently at Code for America," and the page title is the Wix default "My Site." Use the items below as source material only; Jenn will supply updated copy.

Former featured-work candidates (section dropped; keep for reference only):
- Evaluating Fair Machine Learning Toolkits: https://dl.acm.org/doi/abs/10.1145/3411764.3445604
- TastePaths: exploring music through genre visualization (Spotify, 2022): https://research.atspotify.com/2022/03/tastepaths-enabling-deeper-exploration-and-understanding-of-personal-preferences-in-recommender-systems/
- Giving Voice to Silent Data: https://research.atspotify.com/giving-voice-to-silent-data-designing-with-personal-music-listening-history/
- Eliciting Recommendation Feedback by Voice: https://research.atspotify.com/let-me-ask-you-this-how-can-a-voice-assistant-elicit-explicit-user-feedback/
- [TODO: FAR AI and Code for America work]

Links: Google Scholar https://scholar.google.com/citations?user=jVI__lYAAAAJ&hl=en · LinkedIn https://www.linkedin.com/in/jennthom/ · X https://x.com/jennthom
Career (for the Past work narrative): FAR AI → Code for America → Spotify → Amazon Alexa → IBM Research → Cornell PhD. Press: Popular Science, Ars Technica, Wired, Fast Company, The Atlantic, and others.

## Hosting
- GitHub Pages with the custom domain jennthom.com: add a `CNAME` file containing `jennthom.com`. DNS changes happen at the registrar and are done by Jenn.
- Set a real `<title>` and Open Graph tags ("Jenn Thom: [TODO tagline]").

## Stack
- Plain HTML + CSS, or Jekyll if it's needed for posts. No Tailwind, no React, no UI component libraries, no icon packs.
- One stylesheet, kept under about 300 lines. Use system-light JS, or none at all.
- Must work with GitHub Pages out of the box (no build step beyond Jekyll).

## Analytics
- Cloudflare Web Analytics (cookie-free), via the beacon script just before `</body>` in `index.html`. Keep it; don't add other trackers or a cookie banner.

## Typography (chosen)
- Headline and name: **EB Garamond** (Google Fonts), weight 400 (name 500), italics for the accent words. Headline about 62px on desktop and 38px on mobile (`clamp(38px, 7.6cqi, 62px)` or a vw equivalent); EB Garamond runs small, so don't go below these sizes.
- Body: **Literata** (Google Fonts), 18–20px, line-height 1.55–1.6, measure 60–75 characters. Chosen because it stays crisp on the dark background.
- Labels, nav, footer: **Public Sans**, 12–14px, uppercase with letter-spacing for labels and nav.
- Fonts are self-hosted in `fonts/` (woff2 files plus their SIL Open Font License texts), not loaded from Google Fonts. Load only these three families, with only the weights used.
- Don't use Inter, Poppins, Montserrat, or the system UI font as the primary face.
- Set hierarchy with size and weight, not color.

## Color (dark theme, chosen)
- Background: near-black #141414. It closely matches the black studio background of Jenn's portrait, so the photo blends into the page.
- Text: #ECEAE6 (body/headings) · #C9C5BF (intro paragraph) · #9A958E (labels, captions, footer)
- Divider rules: 1px #2E2E2E
- Accent: #E08A7E (light coral-oxblood), used only for links
- Dark only: no light/dark toggle. Check text contrast stays at 4.5:1 or above.
- No gradients, glows, neon, or glassmorphism.

## Layout
- Content first, in a single column, left-aligned. Start the home page with a one-sentence statement about who Jenn is and what she works on. No hero banner and no CTA button.
- One page only: a single `index.html`, no subpages. The nav is anchor links to sections on the same page.
- Exceptions (not content pages): `projects/`, `resume/` and `contact/` hold redirect stubs that forward old Wix URLs to the matching section of the home page; `404.html` is a styled not-found page. Keep them.
- Sections: Intro (headline + one paragraph) · A Now · B Then · C Contact. No Selected work section.
- Then (career): a short narrative, one paragraph per era, each with one concrete outcome (e.g. Alexa crowdsourcing program behind 20+ Echo features; Spotify HCI lab, products launched 2021–22, 27 patents filed). Org names are linked text, not logos.
- No publications list. Link to Google Scholar once, inline (e.g. in About or Contact).
- Use whitespace generously, but keep the page dense enough to feel substantive, like a good academic homepage.

## Banned (these patterns read as AI or template)
- Three-column feature cards with icons
- Emoji anywhere in the UI
- Fade-in or slide-in scroll animations, parallax
- Pill buttons, rounded-2xl corners with drop shadows on everything
- Gradient text, "badge" labels, stat counters ("85+ citations!")
- Stock illustrations, abstract blob shapes, Lucide/Heroicons
- Placeholder or generic copy ("passionate about building impactful solutions")

## Details that make it feel human
- Underlined links in body text
- Real photos taken by Jenn (if used), not stock
- Small typographic touches: proper curly quotes (“ ”); en dashes only in year ranges, small caps for dates or venues
- A short "last updated" line in the footer

## Copy rules
- Never write or rewrite bio or narrative copy. Use Jenn's text verbatim. If copy is missing, insert `[TODO: copy]` rather than inventing it.
- Microcopy (nav labels, alt text) should be plain and short.
- Headline (Jenn's choice): "I build AI safety research teams, and help their work get adopted." No italics, no accent color.
- The site supports hiring: candidates are a primary reader. The Contact line ends with a link to FAR AI's careers page (https://far.ai/careers), labeled "We’re hiring at FAR AI ↗" and kept on one line.
- No orphans (a single word alone on the last line). Use `text-wrap: balance` on headings and `text-wrap: pretty` on paragraphs, plus a `&nbsp;` between the last two words of the headline and the contact sentence, as a fallback for browsers that ignore `pretty`. Check at both 375px and 1280px.
- No email address or mailto link anywhere on the site. Contact is through the LinkedIn and X links.
- No em dashes in labels or copy. Section labels are styled "A. Now", "B. Then", "C. Contact".
- Never state years of experience anywhere. Show seniority through scope and outcomes instead.

## Workflow
- After each change, describe what changed in 1–2 lines. Don't add features that weren't requested.
- Check the result at mobile (375px) and desktop (1280px) widths. On mobile: headline about 34px (scale with `clamp()`), body 18px, nav wraps under the name, smaller gaps between sections.
