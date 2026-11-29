# Agent guide: The Finer Things Journal

Live site: https://thefinerthingsjournal.com · Repo: github.com/Shamika92/the-finer-things-journal (`main`)
Stack: Astro (static). Hosting: Cloudflare Worker with static assets. **Every push to `main` deploys automatically in about a minute.**

**Deploy setup (don't change):** the site deploys as plain static assets through `wrangler.jsonc` (it uploads `dist/`; wrangler is pinned in `package.json`). Don't delete `wrangler.jsonc` and don't add `@astrojs/cloudflare`. Without `wrangler.jsonc`, Cloudflare sets up the adapter by itself, rebuilds the site during deploy, and the journal posts can disappear (this happened on 27 Nov 2026).

Most work here is **adding a new post**. Follow this guide exactly.

---

## How the owner works

- Keep replies **short and precise**. Give one step at a time.
- The owner writes in Obsidian. They put each post in a folder: `../Images/<Name>/`, containing one `.md` file and its images.
- **Never rewrite their text.** Copy it word for word. Only adjust formatting (see the rules below) and say what you changed.
- Avoid photos of identifiable people that the owner doesn't own. Flag them, and also flag brand campaign images.
- The terminal **can't read the Obsidian vault in iCloud** (permission error). Ask the owner to copy the file into the folder instead.

---

## Adding a post: steps

1. **Read** the `.md` file and **look at every image** in `../Images/<Name>/`.
2. **Choose:**
   - **slug**: kebab-case from the title, e.g. `the-many-lives-of-vermilion`. It becomes the URL `/journal/<slug>`.
   - **category**: one of `culture | art | objects | literature | film` (kept broad on purpose; the Index words carry the specifics) (defined in `src/data/site.ts`).
   - **cover**: a **landscape** image (3:2), at least 1600px wide. The home page shows the newest post large as the lead story and the rest as 3:2 cards. Keep covers in a muted, painterly, editorial tone. Good sources are public-domain paintings and museum images on Wikimedia Commons, Pexels, or the owner's Canva. If a CC BY or CC BY-SA image is used, add the credit in `<p class="credits">…</p>` at the end of the post. Use `coverFocus: top` (or `center 30%` and so on) to keep faces or subjects in frame. Use `coverShape: portrait` only if the owner insists on a tall cover.
   - **image placement**: one image (or a pair) after the section it illustrates.
3. **Convert images** into `public/images/journal/<slug>/` with descriptive filenames. Use JPG, and **never upscale**:
   ```bash
   SRC="../Images/<Name>"; D="public/images/journal/<slug>"; mkdir -p "$D"
   sips -s format jpeg -s formatOptions 86 "$SRC/IMG_1.png" --out "$D/cover.jpg"
   # only for images wider/taller than ~2000px:
   sips -s format jpeg -s formatOptions 84 -Z 2000 "$SRC/big.png" --out "$D/name.jpg"
   # crop black bars from phone screenshots (centered crop):
   sips --cropToHeightWidth <h> <w> "$SRC/Screenshot.png" --out "$D/name.jpg"
   ```
   Social link previews can't show SVGs, so the cover must be a JPG or PNG.
4. **Write** `src/content/journal/<slug>.md` using the template below.
5. **Build and check:** run `npx astro build` (it must finish with no errors), then look at the page (see Verify).
6. **Publish:**
   ```bash
   git add -A && git commit -m "Add post: <Title>" && git push origin main
   ```
7. **Report** in a few lines: the URL, the category, the cover, where the images went, any formatting changes, and anything to flag.
8. **Newsletter (only when asked, and only after the post is live):** if the owner asks to email a post to subscribers, follow `newsletter-after-publish.md` in this folder. It is a local file, kept out of git on purpose because it contains a personal email address. The rules in short: create a Buttondown draft first, never send without the owner's explicit go-ahead, only email the newly published post, and never put the API key in the repo. Do not run this step unless the owner asks for it (the free plan has no RSS-to-email, so sending is manual).

---

## Post template

```markdown
---
title: "Title Exactly As Written"
dek: "One line under the title. Use the owner's subtitle or standfirst if there is one."
seoDescription: "Optional, 140–160 chars, for Google. Name the concrete subjects (people, works, places)."
category: culture
date: 2026-11-15            # publish date (today unless the owner gives one)
cover: /images/journal/<slug>/cover.jpg
coverAlt: "What the cover image shows"
coverShape: portrait        # only for tall covers; omit for landscape
keywords: ["Transience", "Decay", "Patterns"]   # 2-4 index words (see "The Index" below)
# updated: 2026-12-01       # if the post is revised later
# draft: true               # hides the post from the site
---

Body text, verbatim. Use ## for section headings.
```

The schema lives in `src/content.config.ts`. The build fails if a field is wrong.

### Images inside the body

Put raw HTML in the Markdown, with a blank line before and after. **Always wrap the image in `<div class="grain">`** (this adds the film-grain look).

```html
<!-- normal: text-column width -->
<figure>
  <div class="grain"><img src="/images/journal/<slug>/x.jpg" alt="…" loading="lazy" /></div>
  <figcaption>Short caption.</figcaption>
</figure>

<!-- wide: landscape images, paintings -->
<figure class="wide"> … </figure>

<!-- narrow: tall or portrait images -->
<figure class="narrow"> … </figure>

<!-- pair: two images side by side, cropped to 4:5 -->
<figure class="pair">
  <div class="grain"><img src="…a.jpg" alt="…" loading="lazy" /></div>
  <div class="grain"><img src="…b.jpg" alt="…" loading="lazy" /></div>
  <figcaption>One caption for both.</figcaption>
</figure>
```

### Small place/season line under a heading

For list-style posts (e.g. *Tasting the Bloom*), put this right after a `##` heading:
`<p class="meta">Japan · Spring</p>`

### Pulling images from Canva

When images live in a Canva design, export the slide as a PNG at 2× size, then crop out just the photo area with `sips -c <h> <w> --cropOffset <y> <x>`. Never use slides with text baked into them as images.

### Quotes

- Short pull quote: `> text`
- Long quotation: `<blockquote class="long"><p>“…”</p></blockquote>`
- Poetry (keeps line breaks, adds a credit line underneath):
  ```html
  <blockquote class="poem">
  <p>line one
  line two</p>
  <cite>Poet Name, from <em>Poem Title</em></cite>
  </blockquote>
  ```
  Quote only a short excerpt, never a whole poem. If the owner gives screenshots of text, type the text out; never use the screenshot as an image.

### Formatting rules (allowed edits only)

- Remove trailing colons from headings. Make all section headings `##`.
- If a single line break in Obsidian looks like a new paragraph, make it one.
- Use curly apostrophes in the `title` and `dek`.
- Remove the H1 from the body (the title comes from the frontmatter). Drop Substack "Subscribe" blocks.
- Never change the wording, spelling or tone.

---

## Verify

```bash
npx astro preview --port 4321 &   # serves dist/ (rebuild first)
C="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
"$C" --headless=new --disable-gpu --hide-scrollbars --window-size=1300,8000 \
  --virtual-time-budget=15000 --screenshot=/tmp/post.png http://localhost:4321/journal/<slug>
```

- Look at the screenshot. Check that the cover is not cropping out a face, that images sit next to the right sections, and that there's no broken layout.
- A grey or blank cover in a screenshot is usually a **timing glitch**. Retake it with a longer `--virtual-time-budget` before you debug.
- Also check at phone width (`--window-size=500,9000`; 500 is headless Chrome's minimum).

---

## Where things live

| What | Where |
|---|---|
| Posts | `src/content/journal/*.md` |
| Post images | `public/images/journal/<slug>/` |
| Site name, tagline, Instagram, categories | `src/data/site.ts` |
| Post schema | `src/content.config.ts` |
| Article layout and figure styles | `src/pages/journal/[slug].astro` |
| Global styles and colours | `src/styles/global.css` |
| SEO head tags and structured data | `src/layouts/Base.astro` |
| Logo (transparent) / share image | `public/logo-transparent.png` / `public/og-default.jpg` |

The sitemap, RSS feed and `robots.txt` regenerate on every build. Google Search Console is already set up, so no action is needed for new posts.

## The Index (keywords)

Every post has 2-4 `keywords` in its front matter (3 is typical). They feed the **Index** page (`/the-index`, floating words) and one page per word (`/the-index/<word>`), and show at the end of each post. The Index must stay meaningful, so **a word has to earn its place**:

- It is a **central idea** of the post, not an incidental detail or plot point.
- It is a **concept** (Decay, Memory, Thresholds, Ritual), not a thing, place, medium or genre (not Lemon, Kyoto, Film, Still life).
- It is a **thread that could plausibly link future posts**.
- It is **not generic** (avoid Time, Life, Art, Beauty, Culture, History).
- **Reuse existing words** where they genuinely fit. Check the list first: `grep -h '^keywords' src/content/journal/*.md`. Add a new word only for a real new idea.
- When unsure, use fewer words. Review the whole list if it passes about 30 words.
- Capitals don't matter for matching. Use a capital first letter (e.g. "Still life").
- Pick words from the text itself, and tell the owner which words were chosen and why.
- Code: `src/data/keywords.ts`, `src/pages/the-index/`.

---

## Learned conventions (added later)

- **Added research:** when the owner asks for extra facts, add 2-4 lines per section, written as natural, interesting facts (where it is used, what happens to form it). Avoid an academic tone. Their own lines stay verbatim.
- **Images that aren't the owner's:** credit them. Use `<p class="credits">` at the end: photographer and licence for each Wikimedia image used, and a line saying the rest are not ours, with links to similar images. Check the licence on Wikimedia Commons before use. Wikimedia rate-limits (429), so add sleeps and retries.
- **Image quality:** a pair is cropped to 4:5, so give each image about 1000x1250. Cover: landscape, at least 1600px wide. Never upscale. Replace soft or low-resolution photos with licensed sharp ones and credit them.
- **Body text** is 1.3rem (set in `src/pages/journal/[slug].astro`). Headings and captions are separate.
- **Pull quote:** one `>` quote near the top, in the owner's wording if given.
- **Tagline and About:** the tagline is in `src/data/site.ts` and shows in 5 places. About text is in `src/pages/about.astro`. The owner wants it to stay open to bigger subjects (psychology, ideas), not only small objects. Don't change the wording without asking.
- **Analytics:** Google Analytics 4 (ID in `src/layouts/Base.astro`) tracks views, `read_progress` (25/50/75/100%), `share` and `like` events. Cloudflare Web Analytics is also on via automatic setup (no code). Don't add a second tracker.
- **Like and Share:** `src/components/LikeButton.astro` (heart, no public count, event goes to GA) and `ShareStory.astro` (Instagram Story image). The story canvas must not draw SVGs (Safari blocks the export), so the grain is generated in code.
- **Monthly edition ("The Finer Edit"):** `src/content/journal/the-finer-edit-november-2026.md` is the pattern. Canva slides exported as 2560x1440 landscape (laptops) and 1080x1080 square (phones), shown with `<picture>` inside `<div class="edition band">`; each slide is a `<section class="slide" style="--band:#hex">` using the slide's background colour. Styles are at the end of `global.css`. Title format: `THE FINER EDIT: <Month> <Year>` (the name in capitals, the month in normal case). Put each slide's wording in its alt text. Add a credits note saying the images are sourced from the internet.
- **Subtitles (`dek`):** no full stop at the end, sentence case, and clear for search: name the concrete subject (the film, the places, the things) in plain words. Titles may be poetic; the subtitle must not be vague. Always add a `seoDescription` too (140-160 characters), because the dek is the fallback meta description.
- **Not yet done, by choice:** email signup (revisit at 10-15 posts), poems section, named bylines on posts. Don't add these unprompted.

---

## Don't

- Force-push, or rewrite git history.
- Add photos of people without flagging them.
- Upscale images, or commit huge files (keep each image under about 1MB).
- Change design or site settings when the task is "add a post".
