---
layout: post
title: "Decoupling genealogy visualizations: the architecture of OAKS and Topola Studio"
tag:
- genealogy
- topola
- architecture
- oaks
- gedcom
- local-first
comments: true
---

![]({{ site.baseurl }}/images/oaks-topola-studio-header.jpg)

<!-- excerpt-start -->

Over the years, the genealogy community has built a lot of different visualizations: interactive tree charts, fan charts, descendant reports, timelines, statistics views, and DNA inheritance charts. Most of them, however, are tied to a single tool or website. A chart built for [webtrees](https://webtrees.net/) stays in webtrees, an app built for [WikiTree](https://www.wikitree.com/) only reads WikiTree, and a visualization in [Gramps](https://gramps-project.org/) stays inside Gramps.

A similar issue came up in [my previous post on collaborating on family trees]({{ site.baseurl }}/Collaborating-on-building-family-trees/): many people want to keep their genealogy data local and under their own control, especially when it includes living relatives. Yet trying out a different visualization often meant either exporting a GEDCOM file and uploading it to someone else's website, or sticking with whatever views your current application happened to include.

To get around this, I split the problem into three separate pieces: **OAKS** (*Open Ancestry & Kinship Spec*), a read-only protocol for sandboxed genealogy plugins; **Topola Studio**, a client-side workspace that hosts those plugins; and **`oaks-registry`**, a static, Git-backed plugin catalog. Below is an overview of how they fit together and the design decisions behind them.

<!-- excerpt-end -->

## The problem with existing visualizations

When I built the [Topola Genealogy Viewer](https://pewu.github.io/topola-viewer/), the goal was to let anyone open a local GEDCOM file in the browser without uploading it to a server. The limitation became clear whenever I wanted to support another kind of chart. Adding a fan chart, timeline, or biography view meant bringing that code into the main repository and maintaining it there, even though good open-source visualizations already existed elsewhere (written in different frameworks, for different platforms and data formats).

There are really two separate problems here. First is the M × N integration problem: connecting *M* data sources (local GEDCOM files, WikiTree, Gramps, webtrees) to *N* visualizations turns into a collection of one-off integrations and forks. Second is trust. Even when someone publishes a "client-side" web app that opens a local GEDCOM file, you still have to trust that the JavaScript won't quietly send your family tree to a remote server.

What I wanted was a way to write (or wrap) a visualization once, run it against any data source, keep it read-only, and let the browser itself enforce that untrusted plugin code cannot leak private data. Ideally, all of it would run as static files with no backend server.

## Three separate pieces

The project is split across three repositories:

1. **[OAKS](https://github.com/PeWu/oaks)** defines the wire contract and provides a small set of framework-free TypeScript packages (`@oaksjs/plugin`, `@oaksjs/shell`, `@oaksjs/datasource`, and `@oaksjs/devtools`). `@oaksjs/plugin` has zero runtime dependencies and adds only a few kilobytes, so plugins can be written in plain TypeScript, React, or whatever library an existing chart already uses.
2. **[Topola Studio](https://github.com/PeWu/topola-studio)** ([live app](https://pewu.github.io/topola-studio/)) is the reference host ("shell") built on `@oaksjs/shell` and `@oaksjs/datasource`. It is a static, client-side app that loads data, synchronizes multiple panes, and enforces the sandbox.
3. **[`oaks-registry`](https://github.com/PeWu/oaks-registry)** is a static, Git-backed plugin catalog compiled into a [`registry.json`](https://pewu.github.io/oaks-registry/registry.json) feed on GitHub Pages. Discovery is kept separate from the protocol itself: any shell can point at its own registry, load a direct `manifest.json` URL, or bundle plugins directly.

![OAKS and Topola Studio architecture overview]({{ site.baseurl }}/images/oaks-architecture.svg)

Keeping the shell runtime inside `@oaksjs/shell` rather than inside Topola Studio also means another application (for example, a genealogy website or a desktop tool's web UI) can embed OAKS plugins without adopting Studio's UI.

## How OAKS works

### Read-only by design

The first constraint in OAKS is that plugins are strictly read-only. They can query people and families, ask for portraits, and emit events like "the user clicked on person X", but they cannot modify the tree. Editing genealogy data is complex and closely tied to each application's internal model. Leaving it out keeps the protocol small and limits what can go wrong when running third-party code.

### Pull-based queries and eager vs. lazy sources

A local GEDCOM file is *eager*: the host already has the entire tree in memory. A remote API like WikiTree is *lazy*: you cannot download the whole world tree, so you fetch a few generations around a person on demand.

To support both without forcing plugins to care which one they are talking to, OAKS uses on-demand queries for just the part of the tree a visualization needs:

- `getPeople`: fetch specific IDs, optionally expanding a given `depth` along parents, spouses, children, or siblings.
- `getAncestors`: fetch up to `k` ancestor generations from a root person.
- `getDescendants`: fetch up to `k` descendant generations (plus connecting families and spouses).
- `getAll`: return the full dataset on eager sources, or a limited slice around the active root person on lazy sources (marked as partial, along with how many ancestor and descendant generations were included).

Responses also follow an **unfetched frontier** convention: if a person or family references an ID that is not included in the returned slice, more data may exist and the plugin can request it later if the user expands a branch.

### Format negotiation

It is tempting to invent another "universal" genealogy format and expect everyone to rewrite their code for it, though anyone who has dealt with GEDCOM dialects knows how poorly that usually goes.

Instead, OAKS supports four data formats:

- `simple`: a compact format recommended for new plugins.
- `hub`: a richer canonical intermediate model.
- `gedcom`: for GEDCOM-shaped data.
- `wikitree`: for WikiTree-shaped profiles.

Each data source advertises its `nativeFormat`, and each plugin lists its `supportedFormats` in preference order. At boot time, `@oaksjs/shell` picks one format for the session:

1. If the plugin supports the source's native format, the host uses **direct passthrough** (lossless, with no conversion).
2. Otherwise, the host runs a **Hub-and-Spoke** conversion through `hub` (for example, `gedcom → hub → wikitree` or `wikitree → hub → simple`).

In practice, this makes wrapping existing visualizations much easier. A WikiTree app or a GEDCOM-based chart can keep using the format it already expects, while users can still run that WikiTree app on a local GEDCOM file.

### Declarative settings and host UI

Rather than having every plugin build its own settings dialog, sidebar, and color scheme, a plugin returns a simple description of its settings when it finishes starting (supporting checkboxes, dropdowns, numbers, text, and colors). The host renders the controls and pushes updated values, along with the theme (`light` or `dark`), language, root person, and selected person, into the running plugin without recreating the iframe.

## Running untrusted plugins safely

A plain `<iframe>` is not enough to isolate untrusted code. OAKS layers several browser-enforced defenses so that offline plugins run in a **zero-egress** sandbox:

1. Verify the bundle hash before booting. The shell fetches the plugin's single-file JavaScript bundle, checks its `SHA-256` hash against the manifest, and rejects mismatches *before* creating an iframe.
2. Restrict the iframe sandbox. The shell creates an `<iframe sandbox="allow-scripts">` and supplies its HTML inline via the `srcdoc` attribute (rather than loading a remote URL), omitting `allow-same-origin`, `allow-popups`, `allow-forms`, `allow-downloads`, `allow-modals`, and `allow-top-navigation`. That gives the iframe an isolated origin, preventing the plugin from reading the host page's DOM, cookies, or browser storage.
3. Lock down the Content Security Policy (CSP) and load via `blob:`. CSP is the browser mechanism that restricts which network requests and resource loads a page is allowed to make. The iframe's inline HTML includes a `Content-Security-Policy` that blocks all requests and resource loads by default (`default-src 'none'`). The only scripts allowed to run are a small bootstrap script tagged with a fresh one-time random token and local `blob:` URLs. That bootstrap script loads the plugin bundle from an in-memory `blob:` URL (`<script src="blob:...">`, revoking the URL afterward) instead of pasting the JavaScript directly into the iframe's HTML, where a literal `</script>` sequence inside the bundle could close the script tag early and inject arbitrary HTML. If a plugin needs network access, it must declare the exact HTTPS domains upfront in its manifest (no wildcards). The user has to confirm before it runs, and the policy only allows fetching data and images from those domains, never loading external scripts.
4. Block self-navigation exfiltration. Even when network requests are blocked inside an iframe, a script could try to leak data in a URL query string by redirecting the iframe itself (via `window.location` or a meta refresh tag). In production, the host page uses CSP to prevent iframes from navigating to any external URL.
5. Isolate the communication channel. When the iframe loads, the host sends a single startup `postMessage` carrying the bundle text, a one-time token (so the iframe ignores unexpected messages), and a transferred `MessagePort` from a fresh `MessageChannel`. The bootstrap script removes its `window` listener immediately, and all later traffic stays on that private `MessagePort` pair.
6. Tear down on tree switch. Switching datasets destroys the iframe, aborts in-flight queries, closes `MessagePort`s, resets the query cache, and boots a fresh iframe so no JavaScript state leaks across trees.

![OAKS plugin boot sequence and trust boundary]({{ site.baseurl }}/images/oaks-boot-sequence.svg)

During local development you still want fast live reloads, so OAKS includes a Developer Mode for `localhost` that relaxes these sandbox checks while you are working on a plugin. It displays a visible warning banner and is disabled in production builds.

### Shell-mediated capabilities

With everything locked down inside the iframe, portraits, external links, and printing still work by going through the shell over the `MessagePort`:

- `getMedia`: plugins ask for a portrait by `mediaId` (with optional `maxWidth` and `maxHeight`). The host fetches or reads the image, optionally resizes it, and sends the image bytes across the private channel so the plugin can display it locally without ever seeing file paths, credentials, or remote URLs.
- `openPersonLink`: a plugin cannot open arbitrary URLs. When it asks to open a link for a person, the shell checks the requested URL against the URLs reported by the `DataSource` for that person and requires an exact normalized match before opening it.
- `export`: plugins can return `svg`, `png`, `pdf`, or `print-html`. For `print-html`, the shell prints the returned HTML from a separate hidden iframe with JavaScript and network requests disabled.

## Topola Studio

Topola Studio is the reference application built on top of OAKS. Like Topola Genealogy Viewer, it runs entirely in the browser without uploading files to a server, but instead of a single chart it provides a synchronized multi-pane workspace. Here is a short tour showing it in action:

<div style="margin: 15px 0;">
  <iframe
    src="https://www.youtube-nocookie.com/embed/KDp1Sg5XlUg"
    title="Topola Studio Feature Tour"
    style="width: 100%; aspect-ratio: 16 / 9; border: 0; border-radius: 5px;"
    loading="lazy"
    allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
    referrerpolicy="strict-origin-when-cross-origin"
    allowfullscreen>
  </iframe>
</div>

### Multi-pane layouts

You can pick a single pane, a 70/30 main-plus-inspector split, or a 1+2 stacked layout with resizable splitters (and tabs on mobile). Each pane runs in its own isolated session, while Studio keeps the root person, selected person, theme, and language in sync. Clicking a person in a tree chart updates the Person Info page or timeline next to it.

### Data sources and privacy defaults

Studio reads local `.ged` and `.gdz` (GEDZIP) files, remote URLs, built-in sample trees, and WikiTree (including sign-in and Watchlist browsing on `apps.wikitree.com`). Local trees persist in `IndexedDB`, except on the shared WikiTree host where they stay in memory, and portraits bundled inside a `.gdz` archive load completely offline.

### Sharing plugins and self-hosting

You can link directly to an external manifest with `?plugin=` or combine panes with `?panes=`. Studio prompts both before fetching an unfamiliar cross-origin `manifest.json` and before running the verified bundle. Approvals last for the session only, and any network-enabled approval granted on a demo tree re-prompts when you switch to a private dataset.

Because Studio is just static files, it can be hosted on GitHub Pages, `apps.wikitree.com`, any web server, or in Docker. If you want to publish a dedicated website for a single family tree, you can configure Studio to automatically load one `.ged` or `.gdz` file and hide the file-upload and dataset-switching controls. There is also a fully offline build option (for both static hosting and Docker) that bundles the plugin catalog, preview images, and verified plugin files locally, so the whole setup works without internet access and even over plain HTTP on a home network.

## A static plugin registry without a backend

Running a centralized plugin store with user accounts and a database was not something I wanted to maintain. Instead, `oaks-registry` is a Git repository where each plugin lives in its own folder under `plugins/<id>/` (containing `manifest.json`, localized `README` files, and light/dark preview thumbnails) so pull requests don't collide.

Because the registry is part of the supply chain, GitHub Actions runs several checks before compiling everything into `registry.json` and deploying to GitHub Pages:

- Manifest and asset checks verify schema validity, cross-origin (CORS) headers, exact `SHA-256` hash, a 3 MB bundle cap, and raster-only preview images within size limits.
- Cryptographic build provenance (SLSA) verifies that each bundle was built by GitHub-hosted Actions (not a self-hosted runner) from the source repository declared in its manifest. Changing an existing plugin's source repository is blocked unless a maintainer explicitly permits a transfer.
- Headless sandbox smoke tests boot the real bundle in a headless browser inside `@oaksjs/shell` using the production sandbox. They verify non-empty output, exercise theme, language, and root-person switches (including an empty selection) along with declared exports, and assert that the plugin makes no unexpected network requests.
- Tiered PR review separates *Tier 1* pull requests (one existing offline plugin with unchanged permissions and source repository) from *Tier 2* pull requests (new plugins, permission or repository changes, or files outside `plugins/<id>/`, which always require human review). A separate isolated workflow runs an advisory AI review on the pull request diff and attested source commits without checking out or executing untrusted PR code. It can only escalate a Tier 1 PR to human review, never bypass a check or merge.

## What it looks like today

At the time of writing, `oaks-registry` contains **16 plugins**, and all 16 are offline. They cover three of the four OAKS formats:

- `simple` (7): Topola Tree Chart, Arbre-o-matic Fan Chart, Descendant Fan Chart, Donatso Family Chart, Fancy Tree, Life Line Chart, and Person List.
- `hub` (5): Person Info Page, Webtrees Fan Chart, Contextual Family Tree (CFT), Ancestor Lives Timeline, and Relationship Finder.
- `wikitree` (4): Generational Statistics, Lineage Matrix, Surnames List, and X-Chromosome Tree.

Running these side by side on the same local GEDCOM file, or on a live WikiTree profile, is the main payoff of the split. Visualizations written for different communities share one workspace without being rewritten into a single app or granted network access.

## Trade-offs and limitations

The design also has several limitations and trade-offs:

- Direct passthrough is lossless, but converting through `hub` inevitably flattens some source-specific details, much like moving data between programs via GEDCOM.
- Plugins are read-only, so you cannot edit a birth date directly inside a chart; editing stays in your genealogy software.
- Each plugin is packaged as a single JavaScript file, and every open pane runs in its own isolated iframe, which adds some memory and startup overhead compared to a monolithic app. Topola Studio also has to be served over HTTP or HTTPS rather than opened directly as a local file, and self-hosted setups need to make sure reverse-proxy security headers do not block sandboxed plugins from loading.
- Sandboxing, CSP, SHA-256 checks, and SLSA attestations make accidental or casual exfiltration hard, though they cannot defend against browser zero-days. And when future plugins request network access (for map tiles, for example), users will still have to decide whether they trust that origin.

## What's next

One area I am actively exploring is deeper integration with existing genealogy software, especially Gramps, Gramps Web, and webtrees. For desktop Gramps, I am working on a local bridge that connects Topola Studio to a running Gramps database with live selection and edit handoff back to Gramps.

For web-based tools like Gramps Web and webtrees, there are two ways to integrate: either connecting Topola Studio to them as an external viewer (similar to how Topola Genealogy Viewer was integrated), or embedding `@oaksjs/shell` directly inside Gramps Web or webtrees so they become OAKS plugin hosts themselves. Both approaches have their pros and cons, and we'll see which one works better in practice.

I'd also like to see more visualizations join the registry (especially geographic maps and additional community ports). OAKS is built to grow additively via runtime capability negotiation, leaving room for richer features and native formats like Gramps later on.

Topola Studio is live at [pewu.github.io/topola-studio](https://pewu.github.io/topola-studio/). If you maintain a genealogy visualization or app and have thoughts on the protocol, or want to try wrapping a chart as a plugin, please leave a comment or open an issue on GitHub.
