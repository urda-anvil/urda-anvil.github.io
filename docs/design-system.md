# Anvil design system

This document describes the shared CSS and scripts under `site/res/`.
Read it before you change a page layout, a component, or a core script.
The [styleguide](https://anvil.urda.com/styleguide/) shows each component on one page.

## Core assets

Consumers can copy these assets without edits to their implementations.
Load only the optional scripts that a page needs.

| Asset under `site/res/` | Contract                                               |
| ----------------------- | ------------------------------------------------------ |
| `css/anvil-core.css`    | Shared tokens, layout, typography, and components      |
| `js/anvil-pagerail.js`  | Scroll tracking for page outlines                      |
| `js/prism.js`           | Vendored highlighting and copy controls                |
| `js/anvil-analytics.js` | Optional analytics for anvil.urda.com                  |

The core CSS does not fetch fonts, images, or other stylesheets.
The scripts use classic script tags, so they also work without a module server.
Load them with `defer`.

```html
<link rel="stylesheet" href="/res/css/anvil-core.css">
<script src="/res/js/prism.js" defer></script>
<script src="/res/js/anvil-pagerail.js" defer></script>
```

These scripts initialize the current document once.
They do not observe later application mutations.

Copy core assets from the same reviewed commit.
Record that commit in the consumer repository's existing vendor documentation.
Sync a script together with the stylesheet when the script uses new classes.
Do not copy page riders as core assets.

The Forged Status Line site copies `anvil-core.css` and adds its own Copy button with `copy.js`.
That button uses these core selectors: `.code-toolbar`, `.toolbar`, `.toolbar-item`, `.copy-to-clipboard-button` with `[data-copy-state]`, and `.visually-hidden`.
Do not rename or remove them without a change to that site.

That site also copies `site/404.html` without changes.
Keep every path in that page root-relative, such as `/res/css/anvil-core.css`, so the copy works below `/forged-statusline/`.

## Ownership and cascade

Reusable presentation belongs in `anvil-core.css`.
Page stylesheets contain domain-specific accents, content widths, and exceptional spacing.

The rows and outlines of the Bookmarks page and the MCP page are static HTML, so both pages show without JavaScript.
Heading permalinks are static HTML on every page.
Each `h2` and `h3` that has an `id` in `main` ends with one:

```html
<h2 id="example">Example<a class="heading-anchor" href="#example" aria-label="Link to this section">#</a></h2>
```

Core shows the link when a reader hovers over the heading or moves keyboard focus to the link.

Navigation and footer markup remain static and consistent across pages.
This preserves navigation without JavaScript and avoids a runtime template dependency.
Page titles, metadata, content, and relative paths remain page-owned.

Tokens live in the unlayered `:root` rule.
Components live in `@layer anvil`, after the reserved `vendor` layer.
A page rider remains unlayered and overrides normal core declarations.

Import third-party CSS into the vendor layer:

```css
@import url("vendor-lib.css") layer(vendor);
```

Defaults for links and section prose use `:where()`.
Their zero specificity lets a component class override them.
A default still wins over an inherited value and over a browser default.
A component must declare each property that it needs, such as a link underline or a text color.
Keep that constraint when you modify these defaults.

## Tokens and components

The `:root` rule is the canonical token list.
Component accents such as `--chip`, `--mk`, and `--rail` have local fallbacks or draw nothing when unset.
They are inputs to components, rather than global theme tokens.

The [styleguide](https://anvil.urda.com/styleguide/) demonstrates the shared components.
Give a scroll region an accessible label and `tabindex="0"` when needed.

## Page outlines

A `.pagerail` holds ordinary fragment links, written in the page HTML.
`anvil-pagerail.js` tracks valid targets and maintains one current entry per rail.

An entry can carry `a.sub` for a child, `a.dotted` for a mark, or `a.ribbon` for a filled top-level entry.
A dotted entry and a ribbon entry take their color from `--rail`, which an inline style or a `g-*` class supplies.
A current ribbon keeps its fill and shows a light line.

Place the rail and the content inside `.withpagerail`:

```html
<div class="withpagerail">
  <nav class="pagerail" aria-label="On this page">
    <p class="pagerail-title">On this page</p>
    <ul>
      <li><a class="totop" href="#top">Overview</a></li>
      <li><a href="#details">Details</a></li>
      <li><a class="sub" href="#example">Example</a></li>
    </ul>
  </nav>
  <div>
    <h2 id="details">Details<a class="heading-anchor" href="#details" aria-label="Link to this section">#</a></h2>
    <h3 id="example">Example<a class="heading-anchor" href="#example" aria-label="Link to this section">#</a></h3>
  </div>
</div>
```

Each rail link requires an existing target on the page, such as `id="top"` for the top entry.
`li.ruled` adds a divider above an entry.

## Code and disclosures

The vendored Prism 1.29.0 bundle includes JSON, Bash, TOML, and Markdown grammars.
It also includes the Markup grammar, because the Markdown grammar extends it.
It includes Toolbar, Show Language, and Copy to Clipboard plugins.
The bundle header records its upstream sources and license attribution.
Core supplies the token theme and toolbar styles.

```html
<pre class="codeblock"><code class="language-json">{"enabled": true}</code></pre>
```

Use `language-none` for plain text.
Add `.compact` to place the toolbar beside a short code block.
Set `data-toolbar-order="copy-to-clipboard"` when no language label is needed.

A `.disclosure` holds its content as static HTML:

```html
<details class="disclosure">
  <summary>Show the document</summary>
  <pre class="codeblock" data-toolbar-order="copy-to-clipboard"><code class="language-none">The document text.</code></pre>
</details>
```

Keep Prism grammars and plugins at the same version when you update the bundle.
Add a styleguide sample for each new grammar.

## Analytics

The public Cloudflare beacon token lives in `anvil-analytics.js` and nowhere else.
A page that loads the script sends a beacon:

```html
<script src="/res/js/anvil-analytics.js" defer></script>
```

Omit the script when analytics is unwanted.
The script skips `file://` pages and avoids duplicate beacon elements.
