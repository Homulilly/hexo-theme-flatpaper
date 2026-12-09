# Configuration

All theme options live in `themes/flatpaper/_config.yml`. Copy it to `<site>/_config.flatpaper.yml` before editing.

New features and behavior changes are designed around existing-site compatibility. Options that could affect current layouts stay disabled by default in the site config, so most sites can update the theme directly and opt in when needed.

The site name in the header and the meta description are read from the Hexo site `_config.yml` (`title` and `description`).

## Language

FlatPaper localizes its built-in interface text (navigation labels, search states, pagination, ARIA labels, etc.). The language is chosen from the Hexo site `_config.yml` `language` field:

```yaml
language: zh-CN
# or a priority list
language:
  - zh-CN
  - en
```

- Supported languages: `zh-CN` and `en`.
- A string is matched directly; a list is matched in order, and the first supported language wins.
- When `language` is empty, missing, or not supported, FlatPaper falls back to `zh-CN`.

Only the theme's own interface strings are translated. Post content, site data, and your own configuration values are left as written.

The theme ships two example configs: `_config.yml` (Chinese comments and defaults) and `_config.en.yml` (the same keys with English comments and defaults). They share an identical key structure — pick whichever matches your site language as the base for `_config.flatpaper.yml`.

## Fonts

```yaml
google_fonts:
  enable: true
  cdn: https://fonts.googleapis.com
  # text_font: Noto Sans JP:wght@400;700
  # text: ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789
  fonts:
    - Noto Sans SC
  mono:
    - JetBrains Mono
```

- `google_fonts.enable` controls whether FlatPaper injects a Google Fonts stylesheet.
- `fonts` is an ordered list of font names. FlatPaper loads them from Google Fonts and prefers them in the same order for body text.
- `mono` is an ordered list of monospace font names for code blocks. You can configure only `mono` if you want to keep the default body font.
- If you need specific weights, use Google Fonts syntax such as `Noto Sans SC:wght@400;700`. FlatPaper uses the full value for the Google Fonts request and automatically keeps only the font name before `:` in the local CSS font stack.
- `text_font` and `text` are optional and work together. FlatPaper requests `text_font` with Google Fonts `text=`, then places it before `fonts` in the CSS stack.
- `fonts` and `mono` are requested separately without `text`, so regular body text and code glyphs stay complete.
- `cdn` replaces the default `https://fonts.googleapis.com` stylesheet origin. Use a full URL or a plain domain, for example `https://fonts.loli.net` or `fonts.example.com`.
- Font loading uses `display=swap` automatically.

When `text` includes quotes or other punctuation, prefer a YAML literal block:

```yaml
google_fonts:
  text_font: Noto Sans JP:wght@400;700
  text: |-
    ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789 !"#$%&'()*+,-./:;<=>?@[\]^_`{|}~
```

## Background Effect

```yaml
background:
  style: default
```

- `background.style` defaults to `default`, preserving the theme's original subtle paper grain.
- Available values: `default`, `grid`, `line`, `cross`, `dotted`.
- Choosing `grid`, `line`, `cross`, or `dotted` switches to a new lightweight CSS texture. Fixed attachment is limited to desktop pointer devices, while mobile uses normal scrolling backgrounds.

## Menu

```yaml
menu:
  Home:
    link: /
    icon: home
  Archives:
    link: /archives/
    icon: archive
  Site:
    icon: folder
    item:
      Categories:
        link: /categories/
        icon: folder
      Tags:
        link: /tags/
        icon: tag
```

`icon` values are resolved by the built-in icon registry. Unprefixed names prefer Lucide, so `icon: archive` keeps working. Use a prefix for Font Awesome Free 6:

```yaml
menu:
  GitHub:
    link: https://github.com/
    icon: fa-brands:github
  Trash:
    link: /trash/
    icon: fa-solid:trash-can
```

FlatPaper bundles Lucide and Font Awesome Free 6 icon definitions locally. During generation it emits only the symbols used by templates and your config, so generated pages do not load an external icon CDN.

Font Awesome Free 6 icons are by Fonticons, Inc.; SVG icons are licensed under CC BY 4.0. Lucide icons are licensed under ISC. See `source/_data/icons/NOTICE.md`.

## Brand Links

`nav` controls the brandmark link groups. On desktop, these links are opened from the brandmark menu. On mobile, they appear in the sidebar below the author card.

```yaml
nav:
  enable: true
  menu:
    - title: Live DEMO
      item:
        - name: FlatPaperDemo
          link: https://flatpaper.nep.me/
          icon: leaf
        - name: Homulilly
          link: https://homulilly.com/
          icon: https://homulilly.com/images/avatar.jpg
```

## Profile

```yaml
profile:
  role: Daily notes
  bio: Introduce yourself in one or two memorable sentences.
  avatar:
  avatar_shape: square
  site_info:
    posts: /archives/
    categories: /categories/
    tags: /tags/
  social:
    GitHub: https://github.com/yourname
    Email: mailto:you@example.com
  rss:
    enable: true
    path: /atom.xml
```

- `avatar` accepts a path under the site `source/` directory or an absolute URL. Empty value uses the CSS-drawn default avatar.
- `avatar_shape` accepts `square` or `circle`.
- `site_info`: empty/`false` hides an item, `true` shows plain text, and any other non-empty value renders as a link.
- `social` keys auto-match built-in icons: `github`, `twitter`, `x`, `mail/email`, `rss`, `steam`, `bilibili`, `youtube`, `facebook`, `instagram`, `telegram`, `weibo`.
- Object social entries can use any registry name, for example `icon: send`, `icon: fa-brands:mastodon`, or `icon: fa-solid:globe`.
- Object social entries may override the icon or provide inline SVG:

```yaml
social:
  Mastodon:
    url: https://mastodon.social/@yourname
    icon: send
    tooltip: Find me on Mastodon
  Zhihu:
    url: https://www.zhihu.com/people/yourname
    tooltip: Zhihu profile
    svg: '<path d="M2 2 L22 22"/>'
```

- `tooltip` customizes the hover/focus label. When omitted, the social key is used.

> Note: the `svg` field is injected into the page **as raw markup** (it has to
> be, to draw the icon). Only paste path data you trust.

## Welcome Card

```yaml
welcome:
  label: Today's note
  title: Write the days down slowly
  text: Life is not spectacular every day, but there are always moments worth keeping.
  cta_text: Start reading
  cta_link: archives/
  image: /images/welcome.jpg
```

`welcome.image` switches the welcome illustration to a 16:9 cover image. Leave it empty to use the CSS mountain scene.

## Home Opening Hero

```yaml
home_hero:
  enable: true
  title: My Journal
  subtitle: Today
  bio: A short note for readers landing here.
  avatar: /images/avatar.jpg
  avatar_shape: circle
  image:
    - /images/hero-1.jpg
    - /images/hero-2.jpg
  mobile_image: true
  entrance: true
  image_overlay: [0.2, 0.2]
  cta_text: Start reading
  cta_link: "#flatpaper-home-content"
  cta_background: 01
  cta_color: accent
  cta_sticker: heart
  hero_links:
    - name: Archives
      link: /archives/
    - name: Categories
      link: /categories/
    - name: Folio
      link: https://folio.example.com/
      alt: View Folio
  stickers:
    enable: true
    draggable: true
    note_text: Today
    items:
      - image: /images/stickers/memo.png
        alt: Journal sticker
        size: 96
      - image: /images/stickers/github.png
        alt: GitHub
        link: https://github.com/yourname
```

- Default is `enable: false`, so existing home pages are unchanged. It renders only on page 1 of the home pagination.
- When `title`, `subtitle`, `bio`, `avatar`, or social links are omitted, the hero reuses the site title and `profile` config.
- Leave `image` empty to use the built-in scrapbook paper background. Set it to a string for one fixed image, or to an array so the browser randomly picks one on each page load. Images fill the opening screen on wider viewports and narrow screens by default.
- `mobile_image` is both a switch and a source: `true` (default) reuses `image`; `false` makes narrow screens fall back to the paper background so stickers stay readable; a URL such as `/images/hero-mobile.jpg` gives narrow screens (≤760px) their own image, which is handy for a portrait crop. With a dedicated mobile source the hero stays in photo mode, so text and button colours are unchanged; that source never joins the random rotation over the `image` array and is always fixed. Under `image_progressive` the mobile image is the one preloaded on narrow screens, while the blur layer still reuses `image_placeholder`.
- `entrance` controls the entrance animation and is on by default: the paper card drops in, the tape is pressed on, the contents rise, the bookmark tabs swing, the stickers are slapped down one by one and the bottom button comes up last, about 1.7s in total. Stickers wait until the script has placed them before slapping in, and shuffling them replays the slap. Set it to `false` to turn it off; it is also skipped when the system asks for reduced motion.
- `image_overlay` controls the configurable dark overlay on image heroes. Use `[top, bottom]` opacity values from `0` to `1`; the default is `[0.2, 0.2]`.
- `hero_links` adds quick navigation links between the hero bio and social links. When present, it replaces the default wavy divider. Each item needs `name` and `link`; `alt` is optional and is used for labels and external-link confirmation prompts. External links open in a new tab after a visit confirmation.
- Social links in the hero reuse the profile `.socials` styling, tooltip text, and `buttons.style` option.
- With `stickers.draggable: true`, the hero stickers get randomized and can be dragged around the page for the current view. Positions are not persisted.
- `stickers.note_text` changes the text on the built-in note sticker.
- `stickers.items` adds image stickers. The hero renders up to 5 custom stickers, plus the built-in note. `image` is required, while `link` is optional. `size` is optional and clamped to 48-180 pixels. Stickers with `link` show a visit confirmation bubble first and use `alt` in the prompt, such as "Visit GitHub?".
- The bottom sticker CTA scrolls into the home content. `cta_text` changes the visible label; `cta_link` can point to another anchor and offsets for the sticky header.
- The CTA is a CSS-drawn paper card, so it follows dark mode and grows with its label. `cta_background` picks a built-in preset, each a color + sticker pair, and defaults to the neutral `01`:

  | Preset | Color | Sticker |
  | --- | --- | --- |
  | `01` | brown | none |
  | `02` | pink | flower |
  | `03` | brown | bear |
  | `04` | orange | tulip |
  | `05` | green | sprout |
  | `06` | yellow | star |
  | `07` | blue | sparkle |
  | `08` | violet | heart |
  | `09` | blue | tape |

  `random` picks one of the nine on every page load. A custom image path such as `/images/my-cta.webp` switches to an image-backed 180×60 button instead; `cta_color` and `cta_sticker` do not apply then.
- `cta_color` overrides the preset color: `brown`, `pink`, `orange`, `green`, `yellow`, `blue`, `violet`, `accent` (follows the accent color), or a hex value such as `#e8899a`.
- `cta_sticker` overrides the preset sticker: `none`, `flower`, `bear`, `tulip`, `sprout`, `star`, `sparkle`, `heart`, `tape`, or an image path such as `/images/my-sticker.png` (a square transparent PNG/SVG works best). With `random`, a configured `cta_color` or `cta_sticker` stays fixed while the other half is randomized.

## Posts

```yaml
excerpt_length: 96
random_posts: 5
random_posts_pool: 100
latest_posts:
  enable: false
  limit: 5
related_posts: 4
post_top_img:
  mode:
article:
  strong_accent: true
```

- `excerpt_length`: fallback excerpt length when `<!-- more -->` is absent.
- `random_posts`: sidebar random post count. `0` disables the card.
- `random_posts_pool`: latest-post candidate pool. `0` or empty means unlimited.
- `latest_posts`: latest-post card below the post TOC in the article sidebar. Disabled by default; `limit` defaults to `5`.
- `related_posts`: related-post card count. `0` disables the block.
- `post_top_img.mode`: controls article top images. Empty disables the feature.
- `mode: top_img`: only renders when the post front-matter provides `top_img`.
- `mode: fallback`: uses post front-matter `top_img` first, then falls back to `cover`, `thumbnail`, `image`, `banner`, or the first inline image.
- Per-post `top_img: false` disables the top image for that post when the mode is `top_img` or `fallback`.
- `article.strong_accent`: uses the accent color for bold text inside article content. Set `false` to keep plain bold text.

Related posts are scored by shared taxonomy:

- shared category: `+3`
- shared tag: `+2`
- zero-score posts are excluded
- ties are sorted by newer date

## Page Top Images

Standalone pages and special `type:` pages can opt in with page front matter only:

```yaml
---
title: Links
type: links
top_img: /images/pages/links.jpg
---
```

There is no theme-level page top image option. Pages without `top_img` render without a top image, and page top images do not fall back to `cover`, `thumbnail`, `image`, `banner`, or inline images. The guestbook page (`type: guestbook`) is the exception: without `top_img` it uses `cover`.

## Reactions

Custom reaction buttons are useful for reward/donation QR codes. Image popovers open on hover or click.

```yaml
reactions:
  custom:
    - type: image
      name: Weixin
      icon: weixin
      align: right
      image: /images/reward-weixin.jpg
      title: Weixin reward
```

Fields:

- `type`: currently `image`
- `name`: button label
- `icon`: built-in icon name, such as `gift`, `weixin`, `alipay`, `paypal`, `heart`
- `align`: `left` or `right`
- `image`: site path or absolute URL
- `title`: optional popover title

## Search

```yaml
search:
  limit: 0
```

`0` or empty means all posts. Set a number to limit the search index to the latest N posts.

The index is generated at build time as a standalone `flatpaper-search.json` at the site root and fetched lazily when the search panel first opens — it is not inlined into pages.

Users can open search from the header or with `Ctrl+K` / `Cmd+K`.

## Friend-Circle-Lite

```yaml
fcl:
  friend_json:
    enable: true
    path: friend.json
```

- `enable`: generates a Friend-Circle-Lite compatible friend JSON file. Enabled by default.
- `path`: output path. The default produces `/friend.json` at the site root.

The generator reads `rss`, `name`, `link`, and `avatar` from every `link_list` item in `source/_data/links.yml`. Only entries with a non-empty `rss` value are deduplicated by homepage URL and written to Friend-Circle-Lite's `friends` array; `rss` itself is not written to the array. Optional `linkpage` / `link_page` / `linkPage` values are emitted as friend-links page URLs.

The built-in friend-circle page data source is set in page front matter. See the “Friend Circle Page” docs.

## Featured Posts

```yaml
featured:
  - hello-world
  - markdown-elements-showcase
featured_autoplay: 5000
featured_image_zigzag: true
```

- `featured` accepts post slugs, full permalink paths, last path segments, or exact titles. Matching is case-insensitive.
- Renders only on page 1 of the home pagination.
- One featured post renders as a static card.
- Two to four posts render as a carousel.
- `featured_autoplay: 0` disables autoplay.
- `featured_image_zigzag: false` disables the zigzag image edge.

## Visual Options

```yaml
tags:
  style: tape

color: green

tape:
  enable: true
```

- `tags.style`: `tape` or `pill`
- `links.style`: `default` or `tape`
- `buttons.style`: `circle` (default) or `tape` — applies the scrapbook style (ink-blob corners, hand-placed tilt, washi-tape hover) to every icon button: header logo/menu/search/palette/theme toggle, social links, reaction buttons, TOC toggle, search close, and the narrow-screen drawer close
- `color`: `orange`, `purple`, `sakura`, `blue`, `pink`, `green`, or `black`
- On desktop the palette button opens the color menu; on mobile color swatches appear directly in the sidebar drawer.
- The chosen accent is stored in the `flatpaper-accent` cookie.

## Footer

```yaml
footer:
  left: '© {year} By {name}'
  powered:
    enable: true
    prefix: Powered by Theme
    name: FlatPaper
    link: https://github.com/Homulilly/hexo-theme-flatpaper
    row: first
  links:
    -
      - name: Terms
        link: /terms
      - name: Privacy
        link: /privacy
    -
      - name: Flatpaper Tools
        link: https://hexotag.nep.me/
```

`footer.right` is no longer parsed. The right side of the footer is generated from `powered` and `links`.

`left` supports HTML and placeholders:

- `{year}`: current year
- `{name}`: site `_config.yml` `author`

`powered` controls the theme credit:

- `enable`: set to `false` to hide the theme credit
- `prefix`: credit prefix, default `Powered by Theme`
- `name`: theme name, default `FlatPaper`
- `link`: theme link, default FlatPaper repository
- `row`: which row the credit sits in, default `first`
  - `first`: appended to the end of the first link row (rightmost on that row)
  - `last`: appended to the end of the last link row
  - `own`: its own row, above every link row
- You can also set `powered: false` to disable the whole theme credit

The credit is inserted as a link item in its row, so the separator between it and the neighbouring links follows that row's `separator` setting. With no `links` configured the credit takes a row of its own.

`links` controls extra footer links. A flat list renders as one row; nested lists render as multiple rows. Links in the same row use ` · ` as the separator by default. External `http(s)` links open in a new tab automatically.

Link entries accept these fields:

- `name` / `text`: visible text, resolved in that order
- `link`: target URL; omit it to render plain text
- `icons`: array of icon names rendered before the text; set `icons` without `name` for an icon-only link
- `icon`: a single icon, equivalent to a one-item `icons`
- `iconSize`: icon size, default `1em` (follows the footer font size)
- `title`: emitted as the `title` attribute and **not** shown as text, which is what keeps entries with `icons` icon-only. It falls back to visible text only when the entry has neither `name` / `text` nor `icons`, so such an entry never renders as an empty link
- `aria-label`: accessible name; icon-only links fall back to `title` when it is not set

Filing numbers and CC licence icons:

```yaml
footer:
  links:
    - name: ICP License XXXXXXXX
      link: https://beian.miit.gov.cn/
    - link: /copyright
      title: Copyright
      aria-label: Copyright
      icons:
        - fa-regular:copyright
        - fa-brands:creative-commons-by
        - fa-brands:creative-commons-nc
        - fa-brands:creative-commons-nd
```

To hide the theme credit:

```yaml
footer:
  powered: false
```

### Typewriter Effect

`footer.typed` renders an anzhiyu-style typewriter next to the copyright line; `home_hero.typed` takes over the hero bio slot with the same fields. Both are disabled by default.

```yaml
footer:
  typed:
    enable: true
    effect: true        # false shows the first sub entry without typing
    loop: true
    start_delay: 300
    type_speed: 150
    back_speed: 50
    source: 1           # false = sub only | 1 = hitokoto | 2 = yijuzhan | 3 = jinrishici
    # cdn: https://cdn.jsdelivr.net/npm/typed.js@2.1.0/dist/typed.umd.js
    sub:
      - Write the days down slowly
```

- The fetched quote shows first, then the `sub` list loops; sources `1` and `2` append a "from …" line (localised)
- When `sub` is empty: `home_hero.typed` falls back to `home_hero.bio` / `profile.bio`, `footer.typed` to the site `subtitle`
- Typed.js is loaded on demand and requested only once even with both slots enabled
- **A failed load never leaves the slot empty**: on a CDN error or a 6s timeout the first entry is shown as plain text; with `effect: false` Typed.js is not loaded at all
- If the quote endpoint fails it falls back to the `sub` list

## Note Blocks

```yaml
note:
  style: sticky
  icons: true
```

`style` accepts:

- `flat`: left accent strip and soft tinted background
- `simple`: left accent strip and thin border
- `modern`: filled rounded box without left strip
- `sticky`: sticky-note style with square corners and top tape
- `disabled`: removes decorative chrome but keeps semantic structure

`icons: false` removes the circular icon badge.

## Code Blocks

```yaml
code:
  theme: dark
```

`code.theme` accepts `dark`, `sand`, `light`, or `simple`. The value is written to `<body data-code-theme="...">`.

Code blocks include:

- macOS-style title bar
- language badge
- copy button
- collapse button
- line-number highlight on click
- line copy on double-click

## Umami

```yaml
umami:
  enable: false
  host: analytics.example.com
  website_id: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
  domains: example.com,www.example.com
```

When enabled, FlatPaper injects:

```html
<script defer src="https://<host>/script.js" data-website-id="<website_id>" data-domains="..."></script>
```

`host` accepts plain `domain` or `domain:port`. A leading `https://` is stripped automatically. `domains` is optional and accepts a comma-separated string or YAML list.

## Google Analytics 4

```yaml
google_analytics:
  enable: true
  measurement_id: G-12345678
```

When enabled, FlatPaper injects the Google tag at the start of `<head>` on every page:

```html
<script async src="https://www.googletagmanager.com/gtag/js?id=G-12345678"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-12345678');
</script>
```

`measurement_id` accepts only GA4 measurement IDs in the `G-...` shape. Configure it once per site to avoid loading duplicate Google tags.

## AdSense

```yaml
adsense:
  enable: false
  client: ca-pub-1234567890123456
  account: false
  slots:
    post_top:
    post_bottom:
    sidebar:
```

- `client` is the publisher id.
- `account` defaults to `client`; set `false` to skip the account meta tag.
- Slot values may be strings or objects with `slot`, `format`, `layout`, `layout_key`, and `responsive`.
- You still need to place `ads.txt` in the site source if your AdSense setup requires it.

## Comments

```yaml
comments: twikoo
```

Supported values:

- `twikoo`
- `artalk`
- empty / removed: disabled

Comments render on posts and standalone pages (`layout: page`), not index/archive/category/tag pages. A page can opt out with:

```yaml
---
comments: false
---
```

Twikoo:

```yaml
twikoo:
  envId: https://twikoo.example.com
  cdn:
```

Artalk:

```yaml
artalk:
  server: https://artalk.example.com
  site: My Blog
  cdn_css:
  cdn_js:
```

Both systems require self-hosted backends:

- [Twikoo quick start](https://twikoo.js.org/quick-start.html)
- [Artalk deployment guide](https://artalk.js.org/guide/deploy.html)

The frontend SDK loads from jsDelivr by default, locked to major version 2 (`twikoo@2`, `artalk@2`), so it follows 2.x minor and patch releases automatically. The frontend version has to match your backend: if the backend is still on an older major version, or you want to pin an exact version, set a full URL in `cdn`, `cdn_css` or `cdn_js`, for example `https://cdn.jsdelivr.net/npm/twikoo@1.7.9/dist/twikoo.all.min.js`. Keep Artalk's `cdn_css` and `cdn_js` on the same version.

## Fancybox

```yaml
fancybox:
  enable: true
  cdn_css:
  cdn_js:
```

When enabled, post/page content images are wrapped for Fancybox unless the image is already inside a link or has `class="no-zoom"`.

## Custom Injection

```yaml
inject:
  head:
    - <link rel="stylesheet" href="/css/custom.css">
  bottom:
    - <script src="/js/extra.js" defer></script>
```

Entries are emitted verbatim before `</head>` or `</body>`. Only use trusted, self-authored HTML.
