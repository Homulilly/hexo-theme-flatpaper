# Custom Tags and Pages

## Note Tag

```markdown
{% note success %}
A success note.
{% endnote %}

{% note warning Notice %}
When a title is provided, the note renders as a foldable disclosure.
{% endnote %}
```

Supported note types:

- `default`
- `primary`
- `success`
- `info`
- `warning`
- `danger`

Adding a title turns the note into a native `<details>` disclosure.

## VitePress-Style Containers

FlatPaper also rewrites VitePress-style containers to notes:

```markdown
::: success
A success note.
:::

::: warning Notice
When a title is provided, this is foldable.
:::
```

The rewrite happens during `before_post_render`. Containers inside fenced code blocks or four-space-indented code are preserved.

## Tabs Tag

```markdown
{% tabs Tab, 1 %}
<!-- tab -->
**Tab 1**
<!-- endtab -->
<!-- tab Custom name -->
Content...
<!-- endtab -->
{% endtabs %}
```

Arguments:

- first argument: base name for unnamed tabs
- second argument: 1-based default tab index
- `-1` as the second argument enables collapsed mode

In collapsed mode, all tabs start closed and the active tab can be clicked again to collapse.

## Special Pages

`type:` in front matter routes a page to a custom layout:

```yaml
---
title: Links
type: links
---
```

Recognized values:

- `404`
- `links`
- `friends-feed`
- `guestbook`
- `tags`
- `categories`

Anything else falls back to the default page layout.

Standalone pages and special `type:` pages can render a page-local top image by setting `top_img` in that page's front matter:

```yaml
---
title: Links
type: links
top_img: /images/pages/links.jpg
---
```

Page top images only use the current page's `top_img`. There is no theme-level fallback or configuration for pages; leaving `top_img` empty renders no image. The one exception is the guestbook page, which also reads `cover`; see "Guestbook Page" below.

For a static 404 page, create `source/404.md` in the Hexo site:

```yaml
---
title: Page not found
layout: 404
permalink: /404.html
comments: false
---
```

On production hosts, keep `404.html` at the site root and configure the host to use it as the not-found page when required.

## Friends Page Data

`type: links` reads `source/_data/links.yml`:

```yaml
- class_name: DEMO
  class_desc: Example links for testing card rendering.
  flink_style: demo
  link_list:
    - name: GitHub
      link: https://github.com/
      avatar: https://github.githubassets.com/favicons/favicon.svg
      descr: Code hosting and collaboration platform.
      rss: https://github.blog/feed/
```

The markdown body of the page still renders below the card grid.

## Friend-Circle-Lite Data

During generation, FlatPaper reads `source/_data/links.yml` and emits `/friend.json` for Friend-Circle-Lite. Only friend links with a non-empty `rss` field are written:

```json
{
  "friends": [
    ["GitHub", "https://github.com/", "https://github.githubassets.com/favicons/favicon.svg"]
  ]
}
```

Field mapping:

- `name` -> site name
- `link` -> site homepage
- `avatar` -> avatar
- `rss` -> controls whether the entry is written to `/friend.json`; the field itself is not written to the Friend-Circle-Lite array
- `linkpage` / `link_page` / `linkPage` -> optional friend-links page; when present, FlatPaper emits a four-item array for Friend-Circle-Lite backlink checks

In Friend-Circle-Lite `conf.yaml`, point the crawler to the generated file:

```yaml
spider_settings:
  json_url: "https://example.com/friend.json"
```

If a friend's RSS feed cannot be auto-discovered, add it to Friend-Circle-Lite `specific_RSS` with the same `name`.

## Friend Circle Page

`type: friends-feed` reads the Friend-Circle-Lite `all.json` URL from page front matter and renders the article stream with FlatPaper's built-in UI:

```yaml
---
title: Friend Circle
type: friends-feed
comments: false
fcl_all_json: https://raw.githubusercontent.com/OWNER/REPO/page/all.json
page_size: 20
source_label: Source
---
```

`fcl_all_json` can also be written as `all_json`. `page_size` and `source_label` are optional; different pages can point to different `all.json` files.

With a GitHub raw URL, you do not need to bind GitHub Pages or a custom domain to Friend-Circle-Lite's `page` branch.

## Guestbook Page

`type: guestbook` lays the page out as mail spread on the desk. The page title and body are one large postcard at the top. Its "Write a message" stamp jumps to the comment box at the bottom, and the message total is struck beside the stamp as a postmark. The page's own comments are re-rendered as postcards: nickname and date top left, a perforated stamp (the avatar) and a postmark carrying the message date top right, the message on ruled lines. Paper (plain card, airmail border, or a pastel tint of yellow, pink, blue, green, violet or orange), stamp hue, postmark ink and tilt are derived deterministically from the comment id. Cards open latest-first and can be switched to a random order. The regular comment section stays at the bottom of the page — visitors write there, and the message appears on the page after a refresh:

```yaml
---
title: Guestbook
type: guestbook
page_size: 12
---
```

Prerequisite: the theme must have Twikoo (`comments: twikoo` + `twikoo.envId`) or Artalk (`comments: artalk` + `artalk.server`) enabled. Without either, the page shows a hint, the "Write a message" stamp is left out, and the bottom comment section is unaffected.

Behavior notes:

- Only top-level messages are shown (up to the latest 100). Threaded replies live in the comment section below; every postcard has a "view original comment" link that jumps there.
- "Latest / Shuffled" switches the order, and pressing "Shuffled" again deals a new one. Both orders lay cards out left to right, and postcards of different heights pack into the columns automatically.
- Postcards render plain text plus image and emote thumbnails extracted from Twikoo HTML or Artalk markdown/HTML. Rich formatting is not re-rendered, and unsafe image URLs are ignored; the original comment section still shows the full comment UI.
- A very short message (up to 14 characters, one line, no image) is written large. A message longer than 8 lines is folded until the reader presses "Read more".
- Twikoo avatars are printed on the stamps. Gravatar avatars (and mirrors with `/avatar/<hash>` URLs) are requested with `d=blank` and laid over the nickname's initial, so a sender who never set an avatar shows the initial instead of Gravatar's grey placeholder. Artalk's public API returns no avatar URL, so its stamps always use the nickname's initial.
- The place named on each postmark is the site's hostname, and its date is the message date.
- `page_size` controls how many cards render per batch (default 12, max 50); the rest load via the "show more" button.
- The page's markdown body is written on the large postcard at the top and works as an intro; `subtitle` shows under the title. `author` from the site `_config.yml` appears in the "To …" line.
- The large postcard can carry a picture: set `top_img` or `cover` in the front matter. `top_img` wins when both are set, and `top_img: false` turns the picture off. With a picture, the title sits on its lower edge and the "Write a message" stamp is stuck where the picture meets the paper.

## Stacked Album

A set of photos stacked like playing cards: clicking the top one lifts it and slides it to the bottom of the pile (the HyperOS gallery gesture). The top photo is sharp; the ones below are blurred.

```markdown
{% stackalbum %}
![landscape](https://example.com/landscape.jpg "h")
![portrait](https://example.com/portrait.jpg "v")
![auto](https://example.com/auto.jpg)
{% endstackalbum %}
```

- The optional `width,height` argument sets the container size (default `480,480`).
- A markdown title declares orientation per image: `"h"` for a landscape card (480×320) or `"v"` for a portrait one (320×480). An image without one is classified client-side from its own aspect ratio.
- `object-fit: cover` fills the card, so a landscape photo spans the full width with no letterboxing.
- Lift 0.26s → drop 0.38s, with clicks locked while the animation runs so rapid clicks cannot interleave.
- Keyboard accessible: the deck itself takes focus, and `Enter` or `→` advances it (only the top photo is legible while stacked, so without this the rest are unreachable without a pointer). `Space` is deliberately not bound — it is the page-scroll key.
- The container's height is computed from the cards' real footprints, taking whichever is larger: the `height` argument or the space the deck needs. Portrait-heavy or long decks therefore never spill into the text below.
- A narrow container (phone, narrow column) scales the whole deck down to fit. The scale is derived from the room the deck actually has, not from a pixel breakpoint.

### Hover to flip (small deck plus a title list)

`{% stackalbumnav <data.path> %}` renders a small deck plus a title list. Hovering or focusing a title flips its cover to the top of the deck; leaving or blurring restores the configured order. It suits an about-page list — anime, books, films, and the like.

The data path is a required argument: the first segment names a file under `source/_data/` (without the extension) and the rest walks into it with dots, ending at a list. The theme assumes no particular file or key name of its own.

```markdown
{% stackalbumnav about.comic.comic_list %}
{% stackalbumnav anime.list %}
{% stackalbumnav books %}
```

The first example reads `source/_data/about.yml`:

```yaml
comic:
  comic_list:
    - name: Koi's Detective Agency
      href: https://www.bilibili.com/bangumi/media/md28351530
      cover: https://img.example.com/cover.webp
```

Item fields accept aliases, as elsewhere in the theme: the title from `name` or `title`, the link from `href` / `link` / `url`, and the cover from `cover` / `image` / `src`. When the path resolves to nothing, to something that is not a list, or to an empty list, the tag renders nothing.

Behaviour:

- Every image carries `referrerpolicy="no-referrer"`, so hotlink-protected hosts (Bilibili's `i0.hdslb.com` among them) load normally. An image that still fails gets the policy applied and is retried once — scoped to album images, never rewriting other pictures on the page.
- Both `cover` and `href` go through the same URL validation as every other link the theme renders. A rejected entry is dropped whole, so covers and titles can never fall out of step.
- Album images carry `no-zoom`, so the theme's Fancybox pass leaves them alone: a click flips the deck rather than opening a lightbox.
- Without JS the cards stay as ordinary blocks and every photo is fully visible.
- The stylesheet and behaviour ship with the theme's `style.css` / `js/main.js`; nothing is injected into the page as inline `<style>` / `<script>`.

## Reward List

`{% rewardlist %}` lists your supporters as scrapbook-style paper slips. One donor per line, fields separated by `|` in the order `name | amount | date | avatar`; only the name is required:

```markdown
{% rewardlist %}
Homura | ¥100 | 2026-08-14
Madoka | ¥50 | 2026-08-09 | /images/madoka.jpg
{% endrewardlist %}
```

`{% rewardlistfrom <data.path> %}` reads the same fields (`name` / `amount` / `date` / `avatar`) from a list under `source/_data/`; the data path works as it does for `stackalbumnav`. Add `nototal` after either tag to drop the summary line under the list.

See [Features · Reward List](features.md#reward-list) for the full field list, a data file example and the colour rules.
