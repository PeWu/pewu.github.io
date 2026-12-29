# pewu.github.io — Agent Notes

Personal blog for Przemek Więch, built with [Jekyll Now](https://github.com/barryclark/jekyll-now) and hosted on GitHub Pages.

- **Default branch:** `main`
- **No Node/JS build toolchain:** Plain Jekyll site; there is no `package.json` or Prettier config.

## Post Conventions

- **Filename:** `_posts/YYYY-MM-DD-Title-Words.md`
- **Frontmatter:**
  ```yaml
  ---
  layout: post
  title: Your post title
  tag:
    - genealogy
    - gedcom
  comments: true
  ---
  ```
  - Use lowercase `tag` entries (note the singular key `tag`, not `tags`).
  - Include `imagecredit_id` and `imagecredit_name` only for Unsplash/third-party photos; omit them for self-created images.
- **Excerpts & hero images:**
  - Place the hero image directly **above** `<!-- excerpt-start -->` using `![]({{ site.baseurl }}/images/<filename>.jpg)` so index-page excerpts stay text-only.
  - Wrap the opening summary paragraph(s) between `<!-- excerpt-start -->` and `<!-- excerpt-end -->`.
  - Save hero images as wide landscape (~16:9) `.jpg` files in `images/`, sized for 2× Retina inside the `720px` content column (e.g., `1440×810`), with **no overlaid title text** (pairs with Jekyll's `<h1>`).
- **Diagrams:** Jekyll Now does not enable Mermaid; render diagrams as static images in `images/`.

## Voice & Style

- Match existing posts: first-person, pragmatic, calm, and honest about trade-offs and limitations. Avoid marketing hype, AI filler, emoji spam, and em-dash overuse.
