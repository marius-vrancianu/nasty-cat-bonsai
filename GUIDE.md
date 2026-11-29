# Nasty Cat Bonsai — Owner's Guide

Everything you need to run this site yourself, assuming you've never touched
front-end code. Every task below is done **entirely in the browser on
github.com** — no tools to install, nothing on your PC.

---

## 0. The big picture (read this once)

Your site is made of **two GitHub repositories** ("repos" — think of each as
a versioned folder in the cloud):

| Repo | What it holds | When you touch it |
| --- | --- | --- |
| [`nasty-cat-bonsai`](https://github.com/marius-vrancianu/nasty-cat-bonsai) | The website itself: page text, blog posts, design (CSS), templates | Writing posts, editing the About page, changing design |
| [`bonsai-images`](https://github.com/marius-vrancianu/bonsai-images) | All your photos + the gallery's caption file | Adding/updating photos |

Two golden rules:

1. **Saving a change ("committing") does NOT publish it.** The live site at
   <https://marius-vrancianu.github.io/nasty-cat-bonsai/> only changes when
   you run the deploy workflow (section 5). Commit as much as you like —
   nothing goes live until you press the button.
   - This includes the gallery: the photo list (`gallery.json` in
     `bonsai-images`) is read once, **during the deploy**, and baked into
     the page — so gallery edits also go live via the deploy button
     (details in section 1.4).
2. **Every change is reversible.** Git keeps full history; section 6.3 shows
   the two-click undo.

### The three GitHub moves you'll use everywhere

You only ever need these; all sections below reference them.

**A. Edit a file**
1. In the repo, click through folders to the file (e.g. `src` → `about.md`).
2. Click the **pencil icon** (✏️, top-right of the file view).
3. Make your edits in the text box.
4. Click the green **Commit changes...** button → a dialog appears →
   write a short description of what you did → keep
   "Commit directly to the `main` branch" selected → **Commit changes**.

**B. Upload a file**
1. In the repo, navigate **into the folder** where the file belongs
   (e.g. open `gallery/` inside `bonsai-images`).
2. Click **Add file** (top right) → **Upload files**.
3. Drag your file(s) in, write a short commit message → **Commit changes**.

**C. Create a new file**
1. Navigate to the folder it belongs in.
2. Click **Add file** → **Create new file**.
3. Type the file name at the top, the content below → **Commit changes...**

---

## 1. Gallery: adding photos, titles, subtitles, descriptions

The Gallery page shows **exactly** the photos listed in one file:
`gallery.json` in the `bonsai-images` repo. A photo that isn't listed there
never appears, no matter where it's uploaded. That's the whole system.

### 1.1 Prepare the photo (on your PC)

- **Format:** WebP or JPEG, either is fine. The deploy makes its own
  copies of every photo — the small ones in the Gallery grid, the large
  one that opens when someone clicks a card, and the picture Facebook or
  WhatsApp show when a post is shared (see 1.5) — so **no visitor ever
  downloads the file you upload**. It only feeds the deploy. WebP keeps
  the `bonsai-images` repo smaller, which makes deploys a little quicker
  as it grows. To convert/compress for free, use <https://squoosh.app> in
  your browser: drag the photo in, pick WebP, quality ~75, save.
- **Not HEIC.** iPhones save photos as `.heic` by default, and the deploy
  cannot read that format: a `.heic` in the gallery fails the deploy, and
  in a post or on the About page it shows as the hatched "missing" box.
  Either set the phone to shoot JPEG (iPhone: Settings → Camera → Formats →
  **Most Compatible**), or convert before uploading — on Windows, open it
  in Photos → ⋯ → **Save as** → JPEG.
- **Size:** resize so the longest side is **1600–2000 px**. Every copy the
  site shows is cut from this file, and the largest one the viewer uses is
  1800 px wide — so under 1600 px starts to show on big screens, and over
  2000 px buys nothing: it only makes deploys slower and the images repo
  bigger. Phone photos straight off the camera are 5–10× bigger than
  needed.
- **Optional: strip the location.** A phone photo carries the GPS position
  it was taken at, and the `bonsai-images` repo is public, so an original
  there can reveal it (the site's own copies never do). To strip it:
  Photoshop *Export As* with Metadata *None*, or on Windows right-click →
  Properties → Details → *Remove Properties and Personal Information*.
- **Name:** lowercase, no spaces, descriptive: `maple-repot-2026.webp`,
  `tree-10.webp`. **Never reuse a name that already exists** (see 1.4 why).

### 1.2 Upload it — step by step

1. Open <https://github.com/marius-vrancianu/bonsai-images>.
2. Click the **`gallery`** folder.
3. Click **Add file** (top right) → **Upload files**.
4. Drag the photo(s) in (or click "choose your files").
5. Write a short commit message (e.g. `Add maple repot photo`) → green
   **Commit changes**.

The photo is now *stored*, but **not yet in the gallery** — that's the
next step.

### 1.3 List it in gallery.json — step by step

1. Back at the top of `bonsai-images`, click **`gallery.json`** (in the
   file list at the repo root, below the folders).
2. Click the **pencil icon** (✏️, top-right of the file view).
3. Decide where the photo goes: the first entry is the first card on the
   Gallery page, and so on. Newest-first has been the habit.
4. Copy an existing entry — everything from its `{` to its `}` — and
   paste it in that spot. **Mind the commas** (rules below).
5. Edit its fields; what each one does is in the table below.
6. Green **Commit changes...** → **Commit changes**.
7. Deploy (section 5). No need to wait: the deploy reads `gallery.json`
   and the photos straight from the repo's latest commit, so it always
   sees what you just saved. (It used to go through a cache that lagged by
   a few minutes, which is why older notes say to wait five.)

Each entry looks like:

```json
{
  "file": "gallery/maple-repot-2026.webp",
  "species": "Japanese Maple",
  "trees": ["Acer palmatum, anno culto 2024"],
  "style": "Informal upright",
  "date": "Jul 2026",
  "alt": "Japanese maple in a blue glazed pot",
  "notes": "Repotted this spring; the nebari is finally flaring."
}
```

What each field does on the site:

| Field | Where it shows | Notes |
| --- | --- | --- |
| `file` | — | Path of the image inside the repo. Must match exactly. |
| `species` | **Title** — the rust heading on the card and in the lightbox | |
| `trees` | **Tree identity** — powers the "one tree over the years" dropdown at the top of the Gallery | Optional. Always a list, even for one tree: `"trees": ["Ficus benjamina, anno culto 2012"]`. Every photo of the same tree must carry the *exact same* string — **copy-paste it from another of its photos**, never retype. The convention is `Species, anno culto <year training started>`, with a leading `+` for trees no longer in the collection (shown as typed). A photo with several trees in frame (exhibitions, group shots) lists them all — `"trees": ["Ficus benjamina, anno culto 2012", "Murraya paniculata, anno culto 2021"]` — and shows up under each |
| `style` + `date` | **Subtitle** — the small "Informal upright · Jul 2026" line | |
| `notes` | **Description** — longer text, shown only in the lightbox (after clicking) | Optional |
| `ratio` | Shape of the card, and of the photo in the lightbox | **Optional — leave it out.** The deploy measures every photo and shapes its card to fit, uncropped. Only add it to frame a photo *tighter* on purpose, written `"width/height"` (e.g. `"1/1"` crops the card to a square); the card then crops the photo to that shape. Older entries carry exact pixel sizes such as `"1557/1800"` — harmless, and safe to delete |
| `alt` | Screen-reader / SEO description of what's *in* the photo | Optional but good practice. One plain sentence describing the visible scene ("Weeping fig with exposed roots in a green oval pot, against black") — not a keyword list |

**The progression dropdown.** Each unique string across the `trees` lists
becomes an option in the Gallery's dropdown (with its photo count);
picking one shows only that tree's photos, in the same order they have in
this file, and the lightbox arrows stay within that tree. The choice is
reflected in the URL (`…/gallery/#tree=…`), so you can share a link
straight to one tree's history. Photos without a `trees` field simply
never match a dropdown option — fine while you're catching up on tagging.

- **Order of the options:** alphabetical (after "All trees"), with the
  `+`-marked trees no longer in the collection grouped at the end. You
  don't sort anything yourself; where an entry sits in this file only
  decides the order of the *photos*.
- **Spelling is identity.** Two strings that differ by one capital letter,
  a space or a comma are two different trees, and both appear as options.
  If a tree shows up twice in the dropdown, that's the cause.
- **No tags, no dropdown.** If no photo has a `trees` field, the dropdown
  stays hidden and the Gallery just shows everything.
- **It updates on deploy.** The options are built from the manifest baked
  into the page, so a new tree string appears only after the next deploy
  (section 5), like any other `gallery.json` edit.

The dropdown always searches the **whole** gallery, however many photos
are on screen (see 1.6) — it never sees only part of it.

To **add** a photo: copy an existing entry (from `{` to `}`), paste it after
another entry, edit the values. **Watch the commas**: every entry is
separated from the next by a comma, but the *last* entry has no comma after
it. This is the #1 way to break the file — if the deploy workflow fails
with an error mentioning the gallery manifest, you have a stray/missing
comma (the live site stays untouched until you fix it and deploy again).
Paste the file's content into <https://jsonlint.com> to find the exact spot.

- **Reorder** the gallery = reorder the entries.
- **Remove** a photo from the gallery = delete its entry (the file can stay).
- **Change titles/captions** any time = just edit the entry.

### 1.4 When will I see it? (deploy + cache rules)

- `gallery.json` changes (add/remove/reorder photos, edit captions):
  **after the next deploy** — the photo list is baked into the site while
  it's being built, so run the deploy workflow (section 5) when you're done
  editing. (This is what makes the gallery load reliably everywhere and be
  indexable by search engines.)
- **New** image files: show as soon as the deploy that lists them is live.
- **Replacing a photo under the same name** (a better crop, a
  colour-corrected version): fine — upload it over the old one and deploy.
  The deploy recognises a photo by what is in the file, not by its name,
  so it makes fresh copies, drops the old ones, and every visitor gets the
  new picture. (This used to take up to a month to show and was the reason
  for the old "never overwrite" rule. It no longer applies.)
- Hard-refresh your browser (**Ctrl+F5**) when checking.

### 1.5 What the deploy does to your photos (nothing you have to do)

The Gallery grid shows each photo in a card about 350 pixels wide, but the
file you upload is around 2000 px. Handing a visitor the big one to fill a
small card is what used to make the Gallery crawl on a first visit — on a
desktop screen it came to roughly **14 MB before a single tree appeared**.

So the deploy now cuts each photo down to a set of small WebP copies (400,
560, 760 and 900 px wide) and puts *those* in the grid; the browser picks
whichever fits its screen. The same screenful is about **0.3 MB** now.
Clicking a card opens a second, larger set of copies the deploy also cuts
(900, 1300 and 1800 px wide) — about 200 KB instead of the ~700 KB
original, served from the site itself, so it opens quickly. "Open image
in new tab" gives the largest of those. A post's `thumb:` also gets a
1200 px JPEG copy, which is what Facebook and WhatsApp show when the post
is shared.

Your originals stay in `bonsai-images`, untouched, and are never shown to
anyone directly — so the images repo can grow as large as you like
without affecting the site.

You do not have to make these, name them, or upload them. Three things
follow from it that are worth knowing:

- **The first deploy after adding photos takes a little longer** — it has to
  fetch and shrink each new one. Photos it has already seen cost nothing, so
  it is only ever the new ones. One exception: GitHub throws that memory
  away after **about a week without a deploy**, and the next deploy then
  redoes every photo. It still works — it just takes a few minutes longer,
  once.
- **Removing a photo removes its copies.** Take an entry out of
  `gallery.json` (or rename or replace the file) and the next deploy
  deletes the copies it no longer needs, so the published site is only
  ever as big as the gallery you have. That matters because GitHub Pages
  caps a site at 1 GB.
- **A photo listed in `gallery.json` that isn't actually in the repo now
  fails the deploy** rather than showing a hatched box on the live site. The
  error names the file. That is on purpose: a typo is easier to fix when the
  deploy tells you than when a visitor finds it.

Blog images — post thumbnails and the photos inside posts — go through the
same machinery, cut to the sizes those pages draw instead of the gallery's
(see 3.3 and 3.5). The one difference is that a missing blog image does
**not** fail the deploy, so you can publish a post before its photos are
uploaded.

### 1.6 "Show more" — why the Gallery doesn't show everything at once

Once the Gallery passes **50 photos**, it draws the first 50 and puts a
**Show more** button under them, with a count beside it ("Showing 50 of
287 photos"). Each press adds another 50.

This is about scrolling, not speed. On a phone the grid is a single
column, so 300 photos is about 160 screens of flicking to reach the
bottom; 50 is about 27. Nothing is being fetched when you press the
button — every photo is already in the page, just not drawn yet, and a
browser doesn't download a picture it isn't showing.

Three things worth knowing:

- **The dropdown is unaffected.** Picking a tree searches all of your
  photos, not just the 50 on screen. And since a single tree's
  progression is rarely 50 photos, choosing one usually makes the button
  disappear entirely — you see that tree's whole history at once.
- **The lightbox ignores it.** Arrowing through a tree never stops at
  photo 50; the grid quietly draws itself out behind you.
- **Shared links still work.** A link to one photo (`…/gallery/#photo=…`)
  opens it wherever it sits in the gallery, even the 200th.

Nothing to configure. If you ever want a different number, it is the
`BATCH` value near the top of `src/assets/js/gallery.js`.

---

## 2. The About page

The text lives in the **`nasty-cat-bonsai`** repo at `src/about.md`.
Use move **A** to edit it. It's Markdown — plain text with light formatting
(cheat sheet in section 3.4).

**Embedding a photo:** upload the image to the `blog/` folder of
`bonsai-images` (move B — yes, the `blog/` folder is the home for *all*
non-gallery images, About included; they'll never leak into the Gallery
because they're not in `gallery.json`). Then put this line in `about.md`
where you want the photo:

```
{% cdnimg "blog/workbench.webp", "My repotting workbench", "Optional caption under the photo" %}
```

The three parts: file path, alt text (description for screen readers —
required), caption (optional — shows under the image in olive; leave it out
entirely if not wanted).

After editing, **deploy** (section 5) to publish.

**Replacing the sample text with your own.** The page you see today is a
placeholder. When you write the real one:

- Replace everything **between** the `# About` heading and the closing
  `</div>` with your text. Keep the header block at the very top (between
  the two `---` lines), the `<div class="prose">` line and the `</div>`
  at the bottom — they give the page its title, its address and its
  layout.
- The placeholder has two photo lines, `blog/workshop-01.webp` and
  `blog/maple-collection-02.webp`, which is why the page shows two hatched
  boxes today. For each, either upload a photo **under that exact name**
  to `bonsai-images/blog/`, or change the line to your own photo's name,
  or delete the line. A page with no photos at all is fine.
- Photos go in exactly as described above: full size, into `blog/`, no
  resizing by hand. The deploy makes the copies the page shows, and
  measures each photo so it appears uncropped at its own shape.

---

## 3. Blog posts

### 3.1 Creating a post — step by step

1. If the post uses photos, upload them **first** to the `blog/` folder
   of `bonsai-images` (move B; the thumbnail too — see 3.3).
2. Open <https://github.com/marius-vrancianu/nasty-cat-bonsai> and click
   into **`src`** → **`posts`**.
3. Click **Add file** (top right) → **Create new file**.
4. Type the file name at the top: lowercase-with-dashes, ending in `.md`.
   The **file name becomes the URL**:
   `my-first-repotting.md` → `…/blog/my-first-repotting/`.
5. Paste the skeleton below into the big text box and replace its
   contents with yours.
6. Green **Commit changes...** → **Commit changes**.
7. Deploy (section 5) — the post, its RSS entry, its tags, and the
   search index all publish together.

Every post starts with a header block ("front matter") between `---` lines,
then the article text:

```markdown
---
title: My First Repotting
date: 2026-07-15
excerpt: One or two sentences shown on the blog index and in the RSS feed.
thumb: blog/my-first-repotting-thumb.webp
tags: [repotting, maples]
---
The article text starts here, in Markdown.

## A section heading

More text. **Bold**, *italic*, [a link](https://example.com).
```

- `date` must be `YYYY-MM-DD`. The blog index sorts newest-first by this
  date automatically — you never edit the index page itself. The RSS feed
  updates automatically too.
- Don't post-date into the future expecting it to self-publish — the site
  only changes when you deploy.

### 3.2 Tags (and the blog's search box)

Tags are the `tags: [repotting, maples]` line in the front matter —
that one line is *all* you ever do; everything below happens by itself.

- Each tag becomes a **clickable chip** on the post's blog-index card and
  under the post's title. Clicking a chip filters the blog to that tag,
  and the URL becomes `…/blog/#tag=repotting` — shareable, and the
  browser's Back button un-filters.
- **Rules:** short lowercase labels; join multi-word tags with dashes
  (`the-cat`); **reuse exact spellings** across posts (`repotting` and
  `repot` would be two different chips); and **never use the tag `posts`**
  — that name is reserved by the site's machinery.
- To rename or remove a tag, just edit the front matter of the posts that
  carry it and deploy. There is no separate tag registry.
- Tags also travel with each post in the RSS feed.

The **search box** at the top of the blog needs no maintenance at all: it
searches the full text of every post (plus titles, excerpts, and tags),
its index is rebuilt automatically on each deploy, and it doesn't slow
the page — the index only loads when a visitor starts typing. Search and
a clicked tag combine: "posts tagged *repotting* that mention *akadama*".

### 3.3 Thumbnails

`thumb:` is both the small image on the blog index card (cropped to 4:3) and
the lead image shown at the top of the post itself, right below the title and
tags (uncropped, at full column width). Upload it to `bonsai-images/blog/`
(move B), ideally landscape, then reference it in front matter. If you omit
`thumb:`, the card shows the striped placeholder pattern — fine while drafting.

Optional front-matter fields for the lead image:

- `thumbAlt:` — screen-reader description of the image (optional).
- `thumbCaption:` — caption printed under the lead image inside the post (optional).
- `showThumb: false` — keeps `thumb:` on the blog index card and share preview,
  but hides it inside the post (handy if the thumbnail is already one of the
  photos in the article body).

**Upload it at full size.** You used to want to shrink these by hand; you
don't any more. The deploy cuts blog images down the same way it cuts
gallery photos (see 1.5) — the card is drawn 200 px wide and now fetches a
200 px copy instead of the original. On a blog index that is the difference
between a fraction of a megabyte and one full-size photo per post, all at
once.

Unlike a gallery photo, a blog image that isn't uploaded yet does **not**
fail the deploy — the post publishes and the picture shows the hatched box
with its filename on it until you upload the file. You can write the post
first and add the photos after.

### 3.4 Formatting text (Markdown cheat sheet)

| You type | You get |
| --- | --- |
| `## Heading` | Section heading (accent color, like "Timing the repot") |
| `**bold**` | **bold** |
| `*italic*` | *italic* |
| `> quoted text` | The olive italic pull-quote style |
| `- item` (one per line) | Bulleted list |
| `1. item` | Numbered list |
| `[text](https://url)` | Link |
| Blank line | New paragraph (required — a single line break is ignored) |

That's intentionally the whole palette — fonts, sizes, and colors are
global so every post looks consistent (see 6.2 to change them site-wide).

### 3.5 Embedding images

Same as the About page — upload to `bonsai-images/blog/`, then:

```
{% cdnimg "blog/roots-closeup.webp", "Root ball after combing", "More feeder roots than expected." %}
```

Upload the full-size file; the deploy makes the smaller copies the page
actually uses, exactly as it does for `thumb:` above. Same format rules as gallery photos (1.1): JPEG, WebP or PNG — not
HEIC. The three parts are
the filename, the alt text (what a screen reader reads, and what shows if
the picture fails), and an optional caption printed under the photo.

### 3.6 Embedding YouTube videos

Take the video ID from the YouTube URL — the part after `v=`:
`youtube.com/watch?v=`**`dQw4w9WgXcQ`** (in a `youtu.be/...` short link,
it's the part right after the slash). Then:

```
{% youtube "dQw4w9WgXcQ", "Short description of the video" %}
```

You get a full-width, responsive player (privacy-friendly: YouTube sets no
cookies until the visitor presses play).

### 3.7 Publishing and updating

New post or edit → commit → **deploy** (section 5). To fix a typo later:
edit the file (move A), commit, deploy again. To unpublish a post: delete
the file (open it → click the **trash icon** next to the pencil → commit)
and deploy.

To fix a photo in a post, upload the corrected file to `bonsai-images/blog/`
under the **same name** — it replaces the old one — and deploy. Nothing in
the post needs to change.

**Removing the two sample posts.** They are `src/posts/notes-on-repotting-the-autumn-maple.md`
and `src/posts/what-the-cat-taught-me-about-placement.md`; delete them
like any other post, whenever suits you — before your first real post or
after it. The blog simply shows an empty list in between. If anyone
(including you, testing) left a comment on them, the comments system will
email you to say those comments are about to be deleted, with **Keep
them** / **Delete now** buttons (6.1) — pick **Delete now**. Expect that
email one to two weeks after the deploy rather than one: see the note on
deleting many posts in 6.1.

---

## 4. Uploading files — summary table

| What | Which repo | Which folder |
| --- | --- | --- |
| Gallery photo | `bonsai-images` | `gallery/` (+ entry in `gallery.json`) |
| Blog/About photo, post thumbnail | `bonsai-images` | `blog/` |
| Blog post | `nasty-cat-bonsai` | `src/posts/` |
| Page text (About, etc.) | `nasty-cat-bonsai` | `src/` |
| Design (CSS) | `nasty-cat-bonsai` | `src/assets/css/main.css` |

---

## 5. Deploying (publishing) the site

**When do I need a deploy?**

| You changed… | Deploy needed? |
| --- | --- |
| A blog post (new, edited, or deleted) | **Yes** |
| About / privacy text | **Yes** |
| `gallery.json` in `bonsai-images` | **Yes** — straight away, no waiting needed |
| Design (CSS), templates, social links | **Yes** |
| Uploaded a **new** image file | No — it shows up once `gallery.json` or a post references it *and* that change is deployed |
| **Replaced** an image under the same name | **Yes** — the site keeps showing the old picture until the next deploy |

**The button, click by click:**

1. Open <https://github.com/marius-vrancianu/nasty-cat-bonsai> in your
   browser (log in to GitHub if it asks).
2. Under the repository name is a horizontal menu:
   *Code · Issues · Pull requests · **Actions** · …* — click **Actions**.
3. In the **left sidebar**, under "All workflows", click
   **Deploy to GitHub Pages**.
4. A blue banner appears above the list of past runs, saying the workflow
   can be run manually. At the banner's **right edge**, click the grey
   **Run workflow ▾** button.
5. A small panel drops down. Leave "Branch: main" exactly as it is and
   click the green **Run workflow** button inside the panel.
6. Wait a few seconds and refresh the page: a new run appears at the top
   of the list with an amber "in progress" dot. Click it to watch if you
   like.
7. **Green check ✓ = live.** Typically 1–2 minutes; occasionally GitHub
   queues the run for a few extra minutes before starting — that's
   normal, don't re-trigger it. Then hard-refresh the site (**Ctrl+F5**).

**From the phone:** the GitHub mobile app can do the same — open the
repo → **Actions** → *Deploy to GitHub Pages* → **Run workflow**. Publish
from the couch.

**If it fails with a red ✗:** click the run → click the failed job → read
the last lines. If it says **"Deployment failed, try again later"**, that's
a temporary GitHub hiccup — it happens now and then; just run the workflow
again (it has never failed twice in a row here). Any other error: it will
almost always be a typo in a file you just edited (a broken front-matter
`---` block, or a stray comma in `gallery.json` — the error message names
the gallery manifest in that case, and the line and column of the mistake) — recheck your last commit, or see 6.3
to undo it. A failed deploy never breaks the live site; the previous
version stays up until a deploy succeeds.

**The other workflow you'll see: "Check the hills".** It runs by itself when
a commit touches the design side of the site (not for posts, page text or
these docs) and **never publishes anything** — it renders the homepage in a
real browser and checks that the hill backdrop behind the cat still lines up
(a few figures in `main.css` have to agree with the drawings). A red ✗ there
does not mean your deploy failed, and it cannot stop you deploying. If it
goes red after you edited a post or `gallery.json`, it's not your edit —
mention it to whoever maintains the design side.

---

## 6. Everything else you'll eventually wonder about

### 6.1 Comments

Visitor comments are **held for your approval** and appear on the site only
after you approve them. There is no dashboard to visit and nothing to log
into: **you moderate entirely from your inbox.**

Every new comment sends you one email containing the comment itself and
three buttons:

- **Approve** — publishes it. It is live on the site within a minute.
- **Decline** — bins it quietly. Use this for off-topic or duplicate posts.
- **Spam** — bins it *and* blocks the source: any links in it for a year, the
  sender's email for a year, and their IP for 30 days. Anything matching
  those is dropped silently from then on, and you are not emailed about it.
  The page you land on lists exactly what it blocked and has an **Undo**
  button if you misfired.

Each button opens a page with one more button on it. That extra tap is
deliberate: some email scanners visit every link in a message to check it is
safe, and without the confirmation step they would silently approve or bin
real comments.

**Keep the emails.** Each one also carries a *remove this comment later*
link that never expires, so your Gmail archive is your moderation history —
search for the post title to find and unpublish an old comment.

**Writing back.** If a commenter left an address, it is shown in the
moderation email and that email is addressed back to them — so **hitting
Reply in Gmail writes to the commenter**, not to the worker. That is the
whole mechanism: a real answer from you, rather than an automated
notification from a robot.

Nothing on the site ever emails a reader. There is no mailing list and
nothing for anyone to unsubscribe from.

Addresses are stored encrypted, are never shown on the site, and are
**deleted automatically after 90 days** whether you wrote back or not. If
someone asks you to forget their address sooner, the moderation email has a
*forget it now* link that deletes the address and leaves the comment alone.

**Deleting a post deletes its comments.** Once a week the worker checks which
posts still exist. If one has gone, you get an email saying its comments will
be deleted in 30 days, with **Keep them** and **Delete now** buttons. The
delay exists because *renaming* a post looks exactly like deleting one — put
the old name back within the month and the comments reattach on their own.

**Deleting many posts at once** (more than half of them — e.g. going from 3
posts to 1) looks to the worker exactly like a broken deploy, so it waits
one extra week before believing it. If the next weekly check sees the same
number of posts, it goes ahead as usual. Nothing to do on your side; the
email just arrives a week later.

Comments are stored by the worker (Cloudflare), not in GitHub. Setting it up
the first time is **6.10**, and it is all done from a browser. The technical
side, backups and redeploying live in `comments-worker/README.md`.

### 6.2 Changing the design (colors, fonts, spacing)

All design knobs live in **one file**: `src/assets/css/main.css` in
`nasty-cat-bonsai`. The palette is defined once at the top as variables and
used everywhere:

- Light theme: the first `:root { ... }` block (`--washi` paper, `--ink`
  text, `--rust` accent, `--olive` secondary — captions, pull-quotes and
  status lines).
- Dark theme: the `:root[data-theme="dark"] { ... }` block right below it.

Change a value there, commit, deploy — the whole site follows.

One block in that file is **generated and must not be hand-edited**: the
figures between the two `gen-hills.py` marker comments near the top. They
describe the shape of the hills drawn behind the homepage, and they are
written by a script (`tools/gen-hills.py`). Editing them by hand makes the
stylesheet disagree with the drawings, which shows as a faint seam rather
than as anything obviously broken. Everything else in the file is yours.

The typeface is Proza Libre, self-hosted: the font files live in
`src/assets/fonts/` and are declared in `src/assets/css/fonts.css` (no
visitor data goes to Google for font delivery). Swapping the typeface
means replacing those files and declarations plus the `--font` variable
in `main.css` — a bigger job than a color tweak.

Below the variables, the CSS is organized in commented sections (homepage,
gallery, blog...). It's safe to experiment: deploy is manual and undo is
two clicks.

Those comments are **stripped from the copy visitors download** — they are
two thirds of the file, and it is the one file that has to arrive before
anything appears on screen. Nothing is rewritten but the comments, and only
in the built copy; write as many as you like, the repo keeps them all. The
deploy also folds `fonts.css` into the front of that copy, so visitors
fetch one stylesheet rather than two, and shrinks the scripts in
`src/assets/js/` the same way (comments out, names shortened). Edit the
files in the repo as normal — the shrunken copies exist only on the live
site.

### 6.3 Undo — reverting a bad commit

1. In the repo, click the **commit count** ("N commits", right above the
   file list) to see the history.
2. Find the bad commit, click it to review what changed
   (green = added, red = removed).
3. To undo it: click the **⋯ menu** (top-right of the commit page) →
   **Revert changes** → GitHub creates the "opposite" commit → confirm.
   (If Revert offers to open a pull request: create it, then on the PR page
   press **Merge pull request** → **Confirm** — that lands the undo on
   `main`.)
4. Deploy (section 5) to publish the undo.

### 6.4 Social links & email

Defined once in `src/_data/site.js` (`nasty-cat-bonsai`) — edit, commit,
deploy. Homepage and all footers update together.

### 6.5 Changing the homepage hero image

The homepage uses two hero sets in `src/assets/img/` — `hero.*` in the light
theme and `hero-dark.*` in the dark theme — each served as **five files**:
the JPEG fallback (`hero.jpg` / `hero-dark.jpg`) plus four compressed copies
the browser prefers when it can (`.avif`, `.webp`, and 800px-wide
`-800.avif` / `-800.webp` for phones). To swap either hero, replace **all
five** files in its set (move B into `src/assets/img/`, same names — GitHub
will overwrite). Make the compressed copies for free at
<https://squoosh.app>: drag the new image in, export once as AVIF (quality
~60) and once as WebP (quality ~80), then repeat with the width resized to
800 px. Replacing only the `.jpg` would leave most visitors seeing the old
picture.

**Export `hero.jpg` itself at quality ~86, not at maximum.** Almost no
browser ever fetches it — they all take the AVIF or WebP above — but it
is the picture Facebook, WhatsApp and the rest show when somebody shares
a link to the site, so it travels further than any other file here. The
one in the repo came in at 1.1 MB straight out of the editor and is 287 KB
now, with the title lettering pixel-for-pixel the same. In Squoosh, tick
**"Turn off chroma subsampling"** when you export it: it costs a few KB
and keeps the red katakana from smearing at its edges.

**Important:** the homepage geometry (the mat/stroke and the position of
the nav) is computed from this image's exact proportions (1134×1286, ratio
0.8818; `hero-dark.*` matches at 902×1024). A same-proportioned image drops
right in; a different shape needs three constants updated in `main.css`
(search for `0.8818` — the comments there show the math) and the
`width`/`height`/`sizes` values on the homepage `<picture>` in
`src/index.njk`.

### 6.6 Theme toggle

The moon/sun button top-right of every inner page — and, on the homepage,
the sun in the sky behind the cat (click it). Every visitor starts in light;
dark is a per-visitor choice remembered by their browser. There's nothing to
maintain; it just works.

### 6.7 What not to touch (unless you mean it)

- `eleventy.config.js`, `package.json`, `package-lock.json`,
  `src/_data/gallery.js`, everything in `.github/workflows/` — the build
  machinery.
- `tools/` — the scripts that draw and check the homepage hills (see 6.2).
- `comments-worker/` — the comments backend; it has its own README and is
  redeployed separately (6.10).
- `src/_includes/` — page templates (HTML skeletons). Editable, but a typo
  here breaks every page at once, so change one thing at a time and deploy
  after each.
- The `_site/` folder never appears in the repo — it's generated during
  deploy. If you see build output locally, don't upload it.

### 6.8 Optional: previewing on your PC before deploying

Not required (that's what manual deploy + easy revert are for), but if you
want a true local preview: install Node.js LTS from <https://nodejs.org>,
then in a terminal:

```
git clone https://github.com/marius-vrancianu/nasty-cat-bonsai
cd nasty-cat-bonsai
npm install
npm start
```

Open <http://localhost:8080/nasty-cat-bonsai/>. It live-reloads as you edit
files. (As an RPA developer you'll be fine — but genuinely, the
edit-on-GitHub workflow covers everything.)

Out of the box the preview downloads your photos from GitHub one by one,
which can lag a few minutes behind a fresh upload and remembers a photo by
name for 30 days. To preview exactly what a deploy would build, clone the
images repo beside this one and point the preview at it:

```
git clone https://github.com/marius-vrancianu/bonsai-images ../bonsai-images
```

then start the preview with `IMAGES_DIR` set — in PowerShell
`$env:IMAGES_DIR="../bonsai-images"; npm start`, in a Linux/macOS terminal
`IMAGES_DIR=../bonsai-images npm start`. A `git pull` in that folder picks
up whatever you have uploaded since.

### 6.9 URLs, RSS, favicon

- New posts get `…/nasty-cat-bonsai/blog/<file-name>/` automatically.
- RSS feed: `…/nasty-cat-bonsai/feed.xml` (the footer's RSS icon) — updates
  itself from your posts on every deploy, and carries the full article
  text (with images) so subscribers can read entirely in their feed
  reader.
- Search engines get a `sitemap.xml` and `robots.txt`, both generated on
  every deploy — nothing to maintain. (Optional: submit the sitemap once
  at <https://search.google.com/search-console> to see what people search
  for to find you.)
- Sharing a link (Facebook, WhatsApp, etc.) shows a preview card: posts
  use their `thumb:` image and `excerpt:`, everything else the hero. Set
  both in a post's front matter to control how it looks when shared.
- The browser-tab icon is a small hand-drawn bonsai, the file
  `src/assets/img/favicon.svg` — upload a replacement under the exact
  same name (move B) to change it.

### 6.10 Setting up the comments worker (one time)

> **Already done for this site** (September 2026): the storage ID and the
> worker address are in the repo and the worker is live. Nothing here needs
> repeating. The steps stay for the day you rebuild it — a new Cloudflare
> account, a lost key — and step 8's table is the list to check if comments
> ever stop arriving.

You need no software on your PC for this — no Node, no git, no command line.
Two free accounts, a few values pasted into GitHub, and a button. Budget
twenty minutes.

**Step 1 — Cloudflare account.** Sign up at <https://dash.cloudflare.com/sign-up>
with any email. It will push you to add a website or buy a domain: **skip
that**, you never need one.

**Step 2 — Make the storage.** In the Cloudflare dashboard, left sidebar →
**Storage & Databases** → **KV** → **Create a namespace**. Call it
`COMMENTS`. It appears in the list with an **ID** next to it — a long string
of letters and numbers. Copy it.

**Step 3 — Paste that ID into the repo.** On GitHub, open
`comments-worker/wrangler.toml`, click the pencil icon, and replace the
value after `id =` under `[[kv_namespaces]]` with the new ID (keep the
quote marks). Commit.

**Step 4 — Find your worker address.** In Cloudflare, **Compute (Workers)** →
**Workers & Pages**, then scroll to the **Account details** box near the
bottom. The **Subdomain** row is what you want — it was assigned when you
made the account, so there is nothing to choose and no prompt to wait for.
(The page will also say "No projects found" until the first deploy. That is
expected.)

Your worker's address is its name from `wrangler.toml` on that subdomain:

```
https://nasty-cat-comments.marius-v-vrancianu.workers.dev
```

That address is already filled into **both** files it belongs in —
`comments-worker/wrangler.toml` (`WORKER_URL`) and `src/_data/site.js`
(`apiUrl`). You only need to touch them if the subdomain ever changes.

**Step 5 — Cloudflare API token.** In Cloudflare, click your profile icon
(top right) → **Profile** → **API Tokens** → **Create Token**. Choose the
**Edit Cloudflare Workers** template, accept the defaults, create it, and
**copy the token now** — it is shown only once.

**Step 6 — Resend account.** Sign up at <https://resend.com/signup>
**using the Gmail address you want moderation mail to arrive at** — this
matters, because without a domain Resend only delivers to the account owner.
Then **API Keys** → **Create API Key**, permission **Sending access**, and
copy the `re_...` key. Ignore everything about verifying domains.

**Step 7 — Three random keys.** Use your password manager's generator three
times, 32+ characters each, and **save all three in it**. They are:
`SIGNING_KEY`, `EMAIL_KEY`, `HASH_KEY`. Losing `EMAIL_KEY` makes every stored
email address permanently unreadable.

**Step 8 — Put the six values into GitHub.** In this repo → **Settings** →
**Secrets and variables** → **Actions** → **New repository secret**, six
times:

| Name | Value |
|---|---|
| `CLOUDFLARE_API_TOKEN` | from step 5 |
| `SIGNING_KEY` | first random key |
| `EMAIL_KEY` | second random key |
| `HASH_KEY` | third random key |
| `RESEND_API_KEY` | the `re_...` key from step 6 |
| `ADMIN_EMAIL` | your Gmail address |

GitHub encrypts these and never shows them again, which is why you keep your
own copies in the password manager.

**Step 9 — Press the button.** **Actions** tab → **Deploy comments worker** →
**Run workflow**. It runs the test suite first and refuses to deploy if
anything fails. Green tick means the worker is live.

**Step 10 — Try it.** Deploy the site itself (**Actions** → **Deploy to
GitHub Pages** → **Run workflow**), open any post, scroll to the bottom and
leave yourself a comment. Take more than three seconds over it — anything
faster is treated as a bot. Within a minute you should have an email with
**Approve / Decline / Spam**. Approve it, reload the post, and there it is.

If no email arrives, the usual cause is that `ADMIN_EMAIL` does not exactly
match the address that owns the Resend account. Check Gmail's **Promotions**
tab too.

**Changing a key later** means editing the repository secret and running
**Deploy comments worker** again — it pushes all five to Cloudflare on every
run.
