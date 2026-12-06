# NRPF Website Documentation

This document provides guidance for adding and managing content on the National Recording Preservation Foundation (NRPF) website.

## Table of Contents

- [Feature Content](#news--blog-posts)
  - [Add a Blog/Feature Post](#add-a-blog-post)
  - [Add a Press Release](#add-a-press-release)
  - [Add a Podcast Episode](#add-a-new-podcast-episode-complete-workflow)
- [People & Team](#people--team)
  - [Add a Team Member](#add-a-team-member)
  - [Add a Podcast Team Member](#add-a-podcast-team-member)
- [Grants](#grants)
  - [Add a Grant](#add-a-grant)
  - [Open a New CFP](#open-a-new-call-for-proposals-cfp)
- [Programs](#programs)
  - [Add a Program](#add-a-program)
- [Pages](#pages)
  - [Add a Static Page](#add-a-static-page)
- [Redirects](#redirects)
  - [Create a Redirect](#create-a-redirect)
- [Branding & Style](#branding--style)
  - [Color Palette](#color-palette)
  - [Typography](#typography)
  - [Logos & Marks](#logos--marks)
  - [Buttons](#buttons)
  - [Layout Breakpoints & Spacing](#layout-breakpoints--spacing)
  - [Where to Change Styles](#where-to-change-styles)

---

## News & Blog Posts

### Add a Blog Post

Blog posts are stored in the `_posts/` directory with a specific date format in the filename.

**Location:** `_posts/YYYY-MM-DD-post-title.md`

**Required Front Matter Fields:**

```yaml
---
title: "Post Title"
date: 2024-04-14
author: "Author Name"
categories:
  - blog
description: "Brief description for SEO and previews"
layout: post
---
```

**Optional Front Matter Fields:**

```yaml
tags:                        # Free-form keywords (people, places, subjects)
  - National Recording Registry
  - Library of Congress
image: "/images/blog/featured-image.jpg"
image_alt: "Short description of the image"
updated: 2024-06-03          # Date of a substantive revision
fullWidth: true              # Use full-width layout
twitter_card: summary        # Override the default large-image card
```

**Categories vs. tags.** `categories` is a short, controlled list for sorting features. Use only these: `blog`, `news`, `podcast`, `sound files`, `community`, `events`, `fundraising`, `grants`, `video`. Podcast episodes must include `sound files`, which the "latest episode" display depends on. Put everything else (subjects, institutions, people, formats) in `tags`. Capitalize proper nouns there.

**Metadata and social sharing.** The `post` layout builds the page metadata from front matter. Nothing has to be added by hand:

- `description` is used for search results and share previews. Any HTML in it is stripped, but keep it to plain text where you can.
- `image` is the share image. Without one, the default social image is used. Wide images (about 1200×630 or larger) give the best large-image cards. `image_alt` describes the image for screen readers and social platforms. It defaults to the title.
- `author` should match a person's `title` in `_team/` exactly (e.g. "Jesse A. Johnston"). The metadata then links to their profile. If you leave `author` out, NRPF is credited as the author.
- `tags` become search keywords. The first category after `blog` becomes the article section.
- `updated` sets the "modified" date.
- Podcast posts (`podcast_episode: true`) also describe the episode in their metadata, using `episode_number`, `episode_title` and the episode link in `podcast-soundfiles.json`.

**Example:**

```yaml
---
title: "Announcing New Grant Recipients"
date: 2024-12-01
author: "Jesse Johnston"
categories:
  - blog
  - grants
tags:
  - NRPF grants
description: "NRPF awards $150,000 in preservation grants"
image: "/images/blog/grants-2024.jpg"
layout: post
---

We are excited to announce the recipients of our 2024 grant cycle...
```

Posts will automatically appear on the blog page in reverse chronological order.

---

### Add a Press Release

Press releases are stored in the `_news/` directory and use a specific layout for formal announcements and media distribution.

**Location:** `_news/YYYY-MM-DD-descriptive-title.md`

**Required Front Matter Fields:**

```yaml
---
title: "Press Release Title"
date: 2024-03-11
location: "Washington, D.C."
author: "Author Name"
leader: "Optional one-sentence teaser shown in bold above the body"
categories:
  - news
  - press releases
type: press release
layout: "press-release"
release:
tags:
  - National Recording Preservation Foundation
  - relevant tag
  - press release
image: images/social/NRPF-mandala-title-white-blue.png
description: "Brief summary for SEO and social media sharing"
---
```

**Field Descriptions:**

- `title`: The headline of the press release
- `date`: Publication date in YYYY-MM-DD format
- `location`: Dateline city and AP state abbreviation, e.g. "Ann Arbor, Mich." or "Washington, D.C.". The layout turns it into an AP dateline ("ANN ARBOR, Mich., Dec. 7, 2026 —") at the start of the first paragraph. Don't type a dateline into the body. If you leave it out, the release has no dateline. The body's first paragraph must be the lead paragraph, not a heading or a bold subhead.
- `author`: Person responsible for the release
- `leader`: Optional. A one-sentence teaser or subheadline, shown in bold above the body (and before the dateline). Inline Markdown such as links and italics works. Use it instead of a bold first line in the body.
- `categories`: Must include `news` and `press releases`
- `type`: Must be set to `press release`
- `layout`: Must be set to `"press-release"`
- `release`: Leave blank (used by the layout)
- `tags`: Array of relevant keywords for categorization
- `image`: Social media sharing image (typically use the default NRPF image)
- `description`: 1-2 sentence summary for previews and SEO

**Example:**

```yaml
---
title: "Librarian of Congress Appoints New Directors to the National Recording Preservation Foundation"
date: 2024-03-11
location: "Washington, D.C."
author: "Jesse Johnston"
categories:
  - news
  - press releases
type: press release
layout: "press-release"
release:
tags:
  - National Recording Preservation Foundation
  - Board of Directors
  - Librarian of Congress
  - audio preservation
  - press release
image: images/social/NRPF-mandala-title-white-blue.png
description: "Dr. Carla Hayden has appointed seven new directors to the National Recording Preservation Foundation's Board of Directors."
---

Dr. Carla Hayden, the 14th Librarian of Congress, has appointed seven new directors to the National Recording Preservation Foundation's Board of Directors, effective immediately...
```

**Press Release Content Guidelines:**

1. **Opening Paragraph**: Include who, what, when, where, and why in the first paragraph
2. **Body**: Provide supporting details, quotes, and background information
3. **Boilerplate**: Include standard information about NRPF
4. **Contact Information**: End with website URL and contact email:
   ```markdown
   For more information, please visit the National Recording Preservation Foundation's website at <https://www.recordingpreservation.org/> or contact [info@recordingpreservation.org](mailto:info@recordingpreservation.org).
   ```

**Tips:**

- Use professional, formal tone throughout
- Include relevant quotes from leadership or stakeholders
- Add hyperlinks to referenced resources or pages
- Keep paragraphs focused and concise
- Use the standard NRPF social image unless there's a specific visual asset

Press releases will appear in the news section and can be distributed to media contacts.

---

### Add a New Podcast Episode (Complete Workflow)

When publishing a new podcast episode, you need to update two files to ensure the episode appears correctly across the site. Follow these steps in order:

#### Step 1: Create a Post for the Episode

Create a feature blog post that provides detailed information about the episode.

**Location:** `_posts/YYYY-MM-DD-soundfiles-descriptive-title.md`

**Example:** `_posts/2025-10-22-soundfiles-citizen-dj.md`

**Required Front Matter:**

```yaml
---
title: "Citizen DJ Drops a New Spin on History"
date: 2025-10-22
categories:
  - blog
  - podcast
  - sound files
  - community
  - audio preservation
  - [other relevant categories]
description: "Brief description for SEO and social sharing (can include HTML tags like <em>)"
image: "/images/podcast/soundfiles-ep04-cover.png"
episode_number: 4
episode_guest: Guest Name
episode_description: "1-2 sentence description (optional, can leave empty)"
episode_date: 2025-10
episode_title: "Citizen DJ: A New Spin on Historical Sound Preservation"
podcast_episode: true
postClass: "page-podcast"
---
```

**Critical Fields:**
- `categories`: **Must include `sound files`** for the episode to appear in Latest Episode
- `episode_number`: Episode number (must match the number in podcast-soundfiles.json)
- `episode_title`: Full episode title (used in Latest Episode display)
- `episode_date`: YYYY-MM format
- `episode_guest`: Name of guest, if episode is primarily an interview or feature
- `podcast_episode`: Set to `true`
- `image`: Episode cover art or promo image
- `description`: Can include HTML tags for formatting
- `postClass`: for pulling in any custom CSS styling in the scss templates, should be "page-podcast"

**NB:** the tag `author` can be used if desirable to list the author of the post on the Features page.

**Post Content Template:**

```markdown
![NRPF Sound Files podcast cover image]({% raw %}{% link images/podcast/soundfiles-ep04-promo-insta2.png %}{% endraw %}){:style="float: left; max-width: 40%; padding: 0 15px 0 0px; margin-top: 0;"}

Opening paragraph introducing the episode and its main topic...

Additional paragraph(s) with more details about the episode content, guests, and topics discussed.

Links to relevant resources mentioned in the episode.

# Listen Now

{% raw %}{% assign episode_data = site.data.podcast-soundfiles.episodes | where: "number", page.episode_number | first %}
{% if episode_data.embed-code %}
{{ episode_data.embed-code }}
{% endif %}{% endraw %}

{% raw %}{% include podcast-subscribe-buttons.html %}{% endraw %}

### Episode Credits

Sound Files is presented by the National Recording Preservation Foundation (NRPF)...

Jesse Johnston, creator of Sound Files and a Clinical Assistant Professor at the University of Michigan School of Information, hosts the podcast. Teresa Carey is the senior producer, editor, and creative lead for Morse Alpha Studios, which produced this podcast. Writing is by Jacob Pinter, field production by Steve Lack, and sound engineering by Ben Carey. Original music by Evan Haywood.

## About the Podcast

{% raw %}{% include podcast-press-kit-button.html %}
{% endraw %}
```

**Important Notes:**
- The episode embed code is automatically pulled from `podcast-soundfiles.json` based on the `episode_number`
- No need to create separate include files for episode players
- The floated image should be episode-specific promo art if available
- if using the above text directly, remove the "raw" tags that are inserted to make the text display correctly in this guide

---

#### Step 2: Add Episode to podcast-soundfiles.json

Add the new episode data to the JSON file. Episodes should be added at the **top** of the episodes array.

**Location:** `_data/podcast-soundfiles.json`

**Add to the top of the `episodes` array:**

```json
{
  "number": 4,
  "title": "Citizen DJ: A New Spin on Historical Sound Preservation",
  "date": "2025-10-22",
  "description": "Explore the amazing world of Citizen DJ, a platform that lets you remix historical sounds in ways you never imagined. Join us, whether you're a history buff or just love fresh music, in this new episode of <em>Sound Files</em>!",
  "link": "https://podcast.recordingpreservation.org/episodes/citizen-dj-a-new-spin-on-historical-sound-preservation",
  "embed-code": "<iframe height=\"200px\" width=\"100%\" frameborder=\"no\" scrolling=\"no\" seamless src=\"https://player.simplecast.com/31fe0359-32a4-4baa-bdde-749419871fb3?dark=false\"></iframe>",
  "published": true,
  "featured": true
}
```

**Field Details:**
- `number`: Episode number (integer, must match `episode_number` in the blog post)
- `title`: Full episode title
- `guest`: Guest name (optional, omit field if no guest)
- `date`: Publication date in YYYY-MM-DD format
- `description`: Short description for episode listings (can include HTML tags like `<em>`)
- `link`: URL to the episode on your podcast hosting platform
- `embed-code`: HTML embed code from Simplecast with escaped quotes (`\"`)
- `published`: Set to `true` to make the episode visible
- `featured`: Set to `true` for featured episodes, `false` otherwise
- `is_trailer`: Only include and set to `true` for trailer episodes (omit for regular episodes)

**Important:** Make sure to escape quotes in the embed-code by using `\"` instead of `"`.

---

#### Step 3: Verify the Episode Displays Correctly

After completing the above steps, the episode should automatically appear in:

1. **Latest Episode Highlight** (`_includes/podcast-latest-episode.html`)
   - Displays the most recent post with `sound files` category
   - Shows episode title, guest, description, and embedded player
   - Links to the full blog post

2. **Most Recent Episodes List** (`_includes/podcast-episodes-recent.html`)
   - Displays the 3 most recent episodes from `podcast-soundfiles.json`
   - Shows episode player and links to blog post if available

3. **All Episodes Page** (`/programs/podcast/episodes/`)
   - Full archive of all published episodes

**Checklist:**
- [ ] Created blog post in `_posts/` with all required front matter fields
- [ ] Included `sound files` in categories
- [ ] Add episode cover image to `images/podcast/...`
- [ ] Add episode social graphic for features to `images/podcast...`
- [ ] Added episode to `_data/podcast-soundfiles.json` at the top of the array
- [ ] Verified `episode_number` matches in both JSON and blog post
- [ ] Ensured embed-code quotes are properly escaped in JSON (`\"`)
- [ ] create correct relative links to graphics and cover image
- [ ] Tested that episode appears in Latest Episode section
- [ ] Confirmed episode shows in Recent Episodes list
- [ ] Checked that blog post link works from episode players

**Common Issues:**
- **Episode doesn't show as Latest:** Ensure blog post has `sound files` in categories and the date is the most recent
- **Embed player not showing:** Check that iframe src URL is correct and quotes are properly escaped in JSON (`\"` not `"`)
- **Episode not linking to blog post:** Verify `episode_number` matches exactly between JSON and post front matter
- **Player appears twice:** Make sure you're using the automatic embed code method (not including a separate episode file)

---

## People & Team

### Add a Team Member

Team members are stored in the `_team/` directory. Each person gets their own markdown file.

**Location:** `_team/firstname-lastname.md`

**Required Front Matter Fields:**

```yaml
---
title: "Full Name"
date: 2024-01-01           # Date added
image: "images/team/firstname-lastname-200.jpg"
jobtitle: "Board Title"    # e.g., "Chair", "Secretary", "Treasurer"
sort_name: lastname        # Used for alphabetical sorting
---
```

**Optional Front Matter Fields:**

```yaml
linkedinurl: "https://www.linkedin.com/in/username"
personal_url: "https://example.com"
short_bio: "Brief affiliation or description"
promoted: true             # Set to true for Board of Directors
weight: 1                  # Lower numbers appear first (for promoted members)
role: board                # Options: "board", "ex-officio", "advisor", "emeritus_director"
staff: true                # Set to true for staff members
staff_role: "Job Title"    # e.g., "Executive Director", "Program Manager"
current_term_start: 2024   # For board members with terms
current_term_end: 2028
```

**Example:**

```yaml
---
title: "Jane Smith"
date: 2024-01-15
image: "images/team/jane-smith-200.jpg"
jobtitle: "Chair"
linkedinurl: "https://www.linkedin.com/in/janesmith"
short_bio: "Example University"
promoted: true
weight: 1
role: board
sort_name: smith
current_term_start: 2024
current_term_end: 2028
---

Jane Smith is the Chair of the NRPF Board of Directors...
```

**Team Member Display Locations:**

- **Board of Directors**: `promoted: true` + `role: board`
- **Ex Officio Members**: `role: ex-officio`
- **Advisory Board**: `role: advisor`
- **Staff Members**: `staff: true`
- **Former Directors**: `role: emeritus_director`
- **SoundFiles podcast**: `soundfiles_team: true` (Note: requires additional metadata fields as noted below)

---

### Add a Podcast Team Member

To add someone to the podcast team (host, producer, editor, etc.), add these fields to their team file:

**Required Fields:**

```yaml
soundfiles_team: true
podcast_role: "Host"       # e.g., "Host", "Producer", "Editor", "Sound Engineer"
podcast_bio: "Bio text specifically for the podcast page..."
podcast_team_order: 1      # Lower numbers appear first
```

**Example:**

```yaml
---
title: "Jesse A. Johnston"
soundfiles_team: true
podcast_role: "Host"
podcast_bio: "Jesse A. Johnston, M.S.I., Ph.D., serves as Executive Director and Secretary of NRPF..."
podcast_team_order: 1
linkedinurl: "https://www.linkedin.com/in/jesseajohnston"
personal_url: "https://www.jesseajohnston.net/"
---
```

The podcast team cards will display on `/programs/podcast/` with the member's photo, role, bio, and links.

---

## Grants

### Add a Grant

Grants are stored in the `_grants/` directory, typically organized by year and recipient.

**Location:** `_grants/YYYY-recipient-name.md`

**Required Front Matter Fields:**

```yaml
---
title: "Grant Project Title"
collection: grants
type: grant
amount: "$25,000.00"
year: 2024
recipient: Organization Name
location: "City, State"
---
```

**Optional Front Matter Fields:**

```yaml
url: "https://organization.org"          # Link to organization
project_url: "https://project-site.org"   # Link to project
image: "/images/grants/project-image.jpg"
```

**Example:**

```yaml
---
title: "Preserving Historic Radio Broadcasts"
collection: grants
type: grant
amount: "$30,000.00"
year: 2024
recipient: "State Historical Society"
location: "Madison, WI"
url: "https://example.org"
---

Funding to support the digitization of master audio recordings...
```

Grants will automatically appear in the grants listing page and can be filtered by year.

---

### Open a New Call for Proposals (CFP)

Opening a new grant cycle requires three steps: creating a new CFP page, uploading application documents, and activating the CFP in site data.

#### Step 1: Create the CFP Page

Create a new file at `_grants/cfp-nrpf-grants-YYYY.md`. Copy the previous year's CFP file as a starting point and update the front matter and body text for the new cycle.

**Required Front Matter Fields:**

```yaml
---
title: "NRPF Grants: 2027 Call for Proposals"
date: 2027-06-01
layout: page
permalink: "/programs/grants/2027-call-for-proposals/"
type: cfp
closed: false
cfp-deadline: 2027-07-31
cfp-application-link: "https://form.typeform.com/to/XXXXXXXX"
---
```

The `permalink` must match the `cfp-relative-link` value you will set in `nrpf_data.yaml` (Step 3). Set `closed: true` after the deadline passes to display a "this CFP is closed" notice at the top of the page.

#### Step 2: Upload Application Documents

Add the PDF documents to [`assets/files/`](assets/files/):

- `YYYY-cfp-notice-v1.pdf` — the official call for proposals notice
- `YYYY-cfp-applyform-v1.pdf` — application questions and instructions

Update the links in the CFP page's "Application Resources" section to point to the new files.

#### Step 3: Activate the CFP in Site Data

Edit [`_data/nrpf_data.yaml`](_data/nrpf_data.yaml) and update the CFP fields:

```yaml
cfp: active                          # change from "inactive" to "active"
cfp-title: "2027 NRPF Preservation Grants"
cfp-deadline: 2027-07-31
cfp-application-link: "https://form.typeform.com/to/XXXXXXXX"
cfp-relative-link: "/programs/grants/2027-call-for-proposals/"
```

Setting `cfp: active` causes the grants program page ([`_programs/nrpf-grants.md`](_programs/nrpf-grants.md)) to automatically display the current CFP notice and deadline. The `cfp-relative-link` must match the `permalink` in the CFP page created in Step 1.

#### Step 4: Close a CFP

When the application deadline passes:

1. Set `cfp: inactive` in `_data/nrpf_data.yaml` — this hides the CFP notice on the grants program page and replaces it with a "no open calls" message
2. Set `closed: true` in the CFP page front matter in the corresponding page located at `_grants/cfp*.md` — this displays a "this call for proposals is closed" notice at the top of the CFP page instead of removing it

---

## Programs

### Add a Program

Programs are stored in the `_programs/` directory.

**Location:** `_programs/program-name.md`

**Required Front Matter Fields:**

```yaml
---
title: "Program Name"
permalink: "/programs/program-name/"
date: 2024-01-01
weight: 1                  # Order in programs listing (lower = higher)
teaser: "Brief description for listings"
layout: page               # or "podcast" for podcast page
description: "Full SEO description"
---
```

**Optional Front Matter Fields:**

```yaml
image: "/images/program-image.jpg"
program_cover_image: "/images/programs/program-name-cover.jpg"   # 720x360px, shown on home page cards
campaign_donate_link: 'https://donate-link-here'
elevator_pitch: "One-line pitch for the program"
```

**Example:**

```yaml
---
title: "NRPF Grants Program"
permalink: "/programs/grants/"
date: 2023-01-01
weight: 1
teaser: "Supporting audio preservation projects nationwide"
layout: page
description: "NRPF provides grants to support audio preservation projects..."
image: "/images/programs/grants-hero.jpg"
---

The NRPF Grants Program provides funding to...
```

---

## Pages

### Add a Static Page

Static pages are stored in the `_pages/` directory.

**Location:** `_pages/page-name.md`

**Required Front Matter Fields:**

```yaml
---
title: Page Title
layout: page
permalink: /page-url/
description: "Page description for SEO"
---
```

**Optional Front Matter Fields:**

```yaml
bodyClass: page-custom-class    # Add custom CSS class
image: "/images/page-hero.jpg"  # Featured image
---
```

**Example:**

```yaml
---
title: About the National Recording Preservation Foundation
layout: page
permalink: /about/
description: "Learn about NRPF's mission and history"
bodyClass: page-about
---

The National Recording Preservation Foundation (NRPF) is...
```

---

## Redirects

### Create a Redirect

Redirects are useful for maintaining old URLs when content moves. Redirect files are stored in the root directory.

**Location:** `redirect-old-page-name.md`

**Required Front Matter Fields:**

```yaml
---
layout: redirect
sitemap: false
permalink: /old-url/
redirect_to: /new-url/
---
```

**Example:**

```yaml
---
layout: redirect
sitemap: false
permalink: /podcast/
redirect_to: /programs/podcast/
---
```

This creates a redirect from `/podcast/` to `/programs/podcast/`.

**Common Use Cases:**

- Moving pages to new locations
- Consolidating content
- Maintaining external links to old URLs
- Providing short URLs for marketing

---

## Branding & Style

All site styling is written in Sass and compiled by Jekyll. The main stylesheet is [`assets/css/style.scss`](assets/css/style.scss), which defines the site's color and font variables at the top and then imports Bootstrap partials, component partials from [`_sass/components/`](_sass/components/), and page-specific partials from [`_sass/pages/`](_sass/pages/).

### Color Palette

All colors are defined as Sass variables at the top of [`assets/css/style.scss`](assets/css/style.scss). Use the variable name (not the raw hex value) when writing new styles so the palette stays consistent.

**Core brand colors:**

| Variable | Hex | Description | Typical use |
| --- | --- | --- | --- |
| `$primary` | `#005687` | NRPF blue | Links, buttons, footer background, banner strips, headings on colored panels |
| `$primary-dark` | `#003654` | Deep blue | Sub-footer background, headings in features/intros/podcast cards |
| `$secondary` | `#78a0e6` | Light blue | Gradient partner to `$primary`, blockquote borders, accent rules |
| `$nrpf-orange` | `#ef7a06` | NRPF orange | Donate button, accent rules and top borders, call-to-action highlights |
| `$nrpf-brown` | `#5a352a` | NRPF brown | Button hover state, home page panel background |
| `$nrpf-cream` / `$cream` | `#ebebd3` | NRPF cream | Accent borders, home page panel background/text |
| `$nrpf-red` | `#a33b20` | NRPF red | Reserved brand color (not currently used in the stylesheets) |

**Neutrals and supporting colors:**

| Variable | Hex | Description | Typical use |
| --- | --- | --- | --- |
| `$black` | `#2f2f41` | Near-black (slightly blue) | Page titles, menu text, donate button label |
| `$steel` | `#5c5a5a` | Warm gray | Default body copy and paragraph text |
| `$white` | `#ffffff` | White | Text on blue backgrounds, footer text |
| `$white-offset` | `#e9f7ff` | Very pale blue | Section backgrounds, hairline borders, dropdown menu background |
| `$nrpf-light-blue` | `#e9f7ff` | Same value as `$white-offset` | Reserved alias (not currently used in the stylesheets) |

**Derived values:**

These are computed from the palette rather than declared separately:

- Link color: `$primary`; link hover: `lighten($primary, 10%)` with underline on hover
- Footer background: `$primary`; footer text: `$white`
- Sub-footer background: `darken($primary, 10%)`; sub-footer text: `$white`
- Donate button hover: `lighten($nrpf-orange, 8%)`

Gradients used in banner strips and team page headings run left-to-right or top-to-bottom from `$primary` to `$secondary`.

### Typography

Two typefaces are used site-wide. Both are loaded from Google Fonts in [`_layouts/default.html`](_layouts/default.html) and assigned to variables in [`assets/css/style.scss`](assets/css/style.scss).

| Variable | Stack | Role |
| --- | --- | --- |
| `$font-family-base` | `Montserrat, Helvetica, Arial, sans-serif, -apple-system` | Body text, navigation, buttons, and all headings inside article content |
| `$font-family-heading` | `"Crimson Text", serif, -apple-system` | Display headings — global `h1`/`h2`, hero/intro headings, footer headings |

**Base sizes** (set on `body` and in [`_sass/components/_type.scss`](_sass/components/_type.scss)):

- Body: 16px, line-height 1.2 (1.3 at `md` and above)
- Paragraphs: line-height 26px, color `$steel`
- Global `h1`: 30px (32px at `md`+), Crimson Text
- Global `h2`: 24px (26px at `md`+), Crimson Text
- Global `h3`: 16px (20px at `md`+)
- `.title` (page title): 48px (50px at `lg`+), color `$black`

**Headings inside page/post content** ([`_sass/components/_content.scss`](_sass/components/_content.scss)) deliberately override the global rules and use Montserrat at normal weight:

- `h1`: 34px, line-height 1.26
- `h2`: 26px, line-height 1.4
- `h3`: 20px, line-height 1.4
- Body paragraphs and list items: line-height 1.56, color `$steel`

**Hero/intro headings** ([`_sass/components/_intro.scss`](_sass/components/_intro.scss)) use Crimson Text at 700 weight, 36px scaling up to 52px on large screens.

**Notes on fonts:**

- Several alternate faces (Playfair Display, Libre Baskerville, Libre Caslon Display, Lora, Average Sans, Lato, Nunito Sans) are commented out in [`_layouts/default.html`](_layouts/default.html). They are kept for reference and are not loaded.
- A self-hosted copy of Playfair Display exists at [`assets/fonts/playfair-display.woff2`](assets/fonts/) with an `@font-face` rule in [`_sass/components/_fonts.scss`](_sass/components/_fonts.scss). That partial's import is commented out in `style.scss`; uncomment it to self-host instead of using Google Fonts.

### Logos & Marks

Logo files live in [`images/logo/`](images/logo/). The header logo is configured in [`_config.yml`](_config.yml) under the `logo:` key (separate desktop and mobile entries with explicit dimensions).

| File | Use |
| --- | --- |
| `NRPF_mandala_nobg_white.png` | Header logo, desktop (128px tall) and mobile (100×100px); transparent background, white mark |
| `nrpf-monogram-logo.png` | Standard monogram |
| `nrpf-monogram-blue-logo.png` | Monogram in NRPF blue |
| `nrpf-monogram-clearblack-logo.png` | Monogram, transparent background, black |
| `nrpf-monogram-clearwhite-logo.png` | Monogram, transparent background, white — for use on dark/blue backgrounds |
| `nrpf-monogram-shadow-logo.png` | Monogram with drop shadow |
| `nrpf-seal-2025.png`, `nrpf-seal-624x596.jpeg` | Official seal |

Other brand assets:

- **Favicon**: `images/favicon-32x32.svg` and `images/favicon.png`
- **Default social sharing image**: `images/social/NRPF-mandala-title-white-blue.png` — used as the `image` value in press releases and any page without its own graphic

### Buttons

Two button styles are defined in [`_sass/components/_buttons.scss`](_sass/components/_buttons.scss). Both use uppercase text, 0.5px letter-spacing, a 6px border radius, and a lift-on-hover transition.

- **`.button`** — standard action button. `$primary` background, white text, 12px/24px padding, 15px font at weight 600. Hover changes the background to `$nrpf-brown`.
- **`.button-donate`** — donation call to action. `$nrpf-orange` background, `$black` text, 16px/40px padding, 1rem font at weight 700. Hover lightens the orange by 8%.

In templates and includes, apply them as a normal `class` attribute on an `<a>` tag. In Markdown, use Kramdown's inline attribute syntax:

```markdown
[Donate Now](https://example.org/donate){:.button-donate}
```

The standard donate call to action on pages is rendered by the [`_includes/donate-box.html`](_includes/donate-box.html) include, which pulls its link and label from [`_data/donate.yml`](_data/donate.yml) unless overridden by `donate_button_link` / `donate_button_text` in page front matter.

### Layout Breakpoints & Spacing

Defined in [`_sass/_bootstrap-variables.scss`](_sass/_bootstrap-variables.scss).

**Breakpoints** (used with the `media-breakpoint-up()` mixin):

| Name | Min width | Container max width |
| --- | --- | --- |
| `xs` | 0 | — |
| `sm` | 576px | 566px |
| `md` | 768px | 740px |
| `lg` | 992px | 960px |
| `xl` | 1300px | 1140px |

**Spacing scale:** the Bootstrap spacer utilities are remapped to a 10px scale — `1` = 10px, `2` = 20px, up through `10` = 100px. The grid gutter is 30px.

### Where to Change Styles

- **Colors, fonts, and global variables:** the top of [`assets/css/style.scss`](assets/css/style.scss)
- **Breakpoints, containers, spacing:** [`_sass/_bootstrap-variables.scss`](_sass/_bootstrap-variables.scss)
- **Global typography:** [`_sass/components/_type.scss`](_sass/components/_type.scss)
- **Article/page body typography:** [`_sass/components/_content.scss`](_sass/components/_content.scss)
- **Reusable components** (header, footer, menus, buttons, cards, podcast blocks): [`_sass/components/`](_sass/components/)
- **Page-specific styles:** [`_sass/pages/`](_sass/pages/) — these are scoped to the body/post class set in front matter (`bodyClass` or `postClass`), e.g. `page-home`, `page-teams`, `page-program`, `page-grant`, `page-press-release`, `page-podcast`

To add styles for a new page type, create a partial in `_sass/pages/`, add an `@import` line for it in `style.scss`, and set the matching `bodyClass` or `postClass` in the page's front matter.

---

## Additional Resources

### Image Guidelines

- **Team Photos**: 200x200px minimum, square crop, stored in `images/team/`
- **Featured Images**: 1200x630px for social media sharing
- **Program/Page Headers**: 1600x900px recommended
- **Program Cover Images (home page cards)**: 720x360px (2:1 ratio) recommended. Images are displayed at ~360x180px on standard screens; 720x360px provides 2× resolution for retina/HiDPI displays. Store in `images/programs/`. Set via the `program_cover_image` front matter field (see Programs section).

### Markdown Tips

- Use `{% raw %}{% link file.md %}{% endraw %}` for internal links to ensure they update correctly
- Use `{% raw %}{{ site.baseurl }}{% endraw %}` or `relative_url` filter for asset paths
- Front matter values can include HTML with `<em>` tags for italics

### Testing Changes Locally

1. Run `bundle exec jekyll serve` to start local server
2. Visit `http://localhost:4000` in your browser
3. Check that new content appears correctly
4. Verify all links work

---

## Getting Help

For questions or issues:
- Check existing files in each directory for examples
- Review Jekyll documentation at https://jekyllrb.com/docs/
- Contact the web administrator

**Last Updated:** 2026-08-19
