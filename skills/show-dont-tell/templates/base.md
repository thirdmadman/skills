# Base document and design system

Start from this shell. Set the actual document language, title, heading and content. Replace the
sample section; omit unused filler and optional TOC. Insert the CSS snippets for chosen
components/charts/diagrams in the same style block and their HTML in the body. Do not link to the
Markdown, add runtime imports, or include the example content in a real deliverable.

The palette and tokens are the shared identity. Use system fonts, 16px relative body text, 14px
secondary text, a restrained blue accent, muted borders and small radii. Use status colors only when
they have meaning, with text. Preserve this identity when designing custom visuals; chart series may
use additional distinguishable colors from the scale, with direct labels. Use larger type where
content needs it. Default to light only.

## Complete base shell

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta name="color-scheme" content="light" />
    <title>Specific answer</title>
    <style>
      :root {
        color-scheme: light;
        --bg: #f6f8fa;
        --surface: #fff;
        --text: #182230;
        --muted: #526173;
        --border: #dce3e9;
        --accent: #28649b;
        --accent-soft: #e6eff8;
        --ok: #247648;
        --ok-soft: #e5f3eb;
        --warn: #9a650f;
        --warn-soft: #fff2d8;
        --risk: #b83c42;
        --risk-soft: #fcebec;
        --surface-muted: #edf1f5;
        --shadow-card: 0 1px 2px rgb(24 34 48 / 5%);
        --series-2: #247648;
        --series-3: #9a650f;
        --series-4: #795a97;
        --s1: 0.25rem;
        --s2: 0.5rem;
        --s3: 0.75rem;
        --s4: 1rem;
        --s5: 1.5rem;
        --s6: 2rem;
        --r1: 6px;
        --r2: 10px;
        --body: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
        --mono: ui-monospace, SFMono-Regular, Consolas, "Liberation Mono", monospace;
      }
      *,
      *::before,
      *::after {
        box-sizing: border-box;
      }
      html {
        font-size: 100%;
        scroll-padding-top: 1rem;
      }
      body {
        margin: 0;
        background: var(--bg);
        color: var(--text);
        font: 400 1rem/1.55 var(--body);
        overflow-wrap: anywhere;
      }
      .sd-page {
        max-width: 72rem;
        margin-inline: auto;
        padding: var(--s4);
      }
      .sd-page > * + * {
        margin-block-start: var(--s6);
      }
      .sd-page
        section:not(
          .sd-grid,
          .sd-compare,
          .sd-metrics,
          .sd-stack,
          .sd-auto-grid,
          .sd-bento,
          .sd-split
        )
        > *
        + *,
      .sd-page header > * + * {
        margin-block-start: var(--s3);
      }
      h1,
      h2,
      h3,
      p,
      figure,
      pre,
      dl,
      dd,
      blockquote {
        margin: 0;
      }
      h1,
      h2,
      h3 {
        line-height: 1.2;
        text-wrap: balance;
        font-weight: 700;
      }
      h1 {
        font-size: clamp(1.65rem, 4vw, 2.5rem);
        letter-spacing: -0.025em;
      }
      h2 {
        font-size: clamp(1.25rem, 2vw, 1.55rem);
        letter-spacing: -0.012em;
      }
      h3 {
        font-size: 1.0625rem;
      }
      p,
      li {
        max-width: 75ch;
      }
      ul,
      ol {
        padding-inline-start: 1.35rem;
        margin-block: 0.5rem;
      }
      li + li {
        margin-block-start: 0.25rem;
      }
      a {
        color: var(--accent);
        text-underline-offset: 0.15em;
      }
      a:focus-visible,
      button:focus-visible,
      summary:focus-visible,
      input:focus-visible,
      select:focus-visible {
        outline: 2px solid var(--accent);
        outline-offset: 3px;
      }
      img,
      svg {
        max-width: 100%;
        height: auto;
      }
      code,
      kbd,
      pre {
        font-family: var(--mono);
        font-size: 0.875rem;
      }
      code {
        overflow-wrap: anywhere;
      }
      :not(pre) > code {
        background: var(--accent-soft);
        padding: 0.08em 0.25em;
        border-radius: 4px;
      }
      pre {
        white-space: pre;
        overflow: auto;
        max-width: 100%;
        padding: var(--s3);
        border: 1px solid var(--border);
        border-radius: var(--r1);
        background: var(--surface);
      }
      pre code {
        font-size: inherit;
      }
      button,
      input,
      select,
      textarea {
        font: inherit;
        color: inherit;
        max-width: 100%;
      }
      button,
      select,
      input:not([type="range"]):not([type="checkbox"]):not([type="radio"]) {
        min-height: 44px;
      }
      button,
      select,
      input:not([type="range"]):not([type="checkbox"]):not([type="radio"]) {
        background: var(--surface);
        border: 1px solid var(--border);
        border-radius: var(--r1);
        padding: var(--s2) var(--s3);
      }
      button {
        cursor: pointer;
      }
      button[aria-pressed="true"] {
        background: var(--accent-soft);
        border-color: var(--accent);
      }
      [hidden] {
        display: none !important;
      }
      .sd-small,
      figcaption {
        font-size: 0.875rem;
        color: var(--muted);
      }
      figcaption {
        margin-top: var(--s2);
      }
      .sd-kicker {
        font-weight: 650;
        font-size: 0.875rem;
        color: var(--accent);
      }
      .sd-grid,
      .sd-compare,
      .sd-metrics,
      .sd-stack {
        display: grid;
        gap: var(--s3);
        grid-template-columns: minmax(0, 1fr);
      }
      .sd-grid > *,
      .sd-compare > *,
      .sd-metrics > *,
      .sd-stack > * {
        min-width: 0;
      }
      .sd-metrics {
        grid-template-columns: repeat(auto-fit, minmax(min(100%, 9rem), 1fr));
      }
      .sd-surface {
        padding: var(--s4);
        background: var(--surface);
        border: 1px solid var(--border);
        border-radius: var(--r2);
        min-width: 0;
      }
      .sd-surface:not(.sd-split, .sd-stack, .sd-kpi, .sd-finding, .sd-option) > * + * {
        margin-block-start: var(--s2);
      }
      .sd-surface--raised {
        box-shadow: var(--shadow-card);
      }
      .sd-surface--flat {
        background: var(--surface-muted);
        border-color: transparent;
      }
      .sd-surface--accent {
        border-inline-start: 4px solid var(--accent);
      }
      .sd-compact {
        padding: var(--s3);
      }
      .sd-auto-grid,
      .sd-bento,
      .sd-split {
        display: grid;
        gap: var(--s3);
        grid-template-columns: minmax(0, 1fr);
      }
      .sd-auto-grid {
        grid-template-columns: repeat(auto-fit, minmax(min(100%, 14rem), 1fr));
      }
      .sd-auto-grid > *,
      .sd-bento > *,
      .sd-split > * {
        min-width: 0;
      }
      .sd-cluster {
        display: flex;
        flex-wrap: wrap;
        gap: var(--s2);
        align-items: center;
        justify-content: space-between;
      }
      .sd-cluster > * {
        min-width: 0;
      }
      .sd-rule {
        border: 0;
        border-top: 1px solid var(--border);
        margin-block: var(--s3);
      }
      .sd-emphasis {
        font-size: clamp(1.75rem, 4vw, 2.5rem);
        font-weight: 700;
        line-height: 1.15;
        font-variant-numeric: tabular-nums;
      }
      .sd-scroll {
        max-width: 100%;
        min-width: 0;
        overflow-x: auto;
        overscroll-behavior-inline: contain;
      }
      .sd-number {
        font-variant-numeric: tabular-nums;
      }
      .sd-row {
        display: flex;
        align-items: center;
        flex-wrap: wrap;
        gap: var(--s2);
      }
      .sd-row > * {
        min-width: 0;
      }
      .sd-narrow {
        max-width: 70ch;
      }
      .sd-mobile {
        display: block;
      }
      .sd-wide {
        display: none;
      }
      @media (min-width: 48rem) {
        .sd-page {
          padding: var(--s6);
        }
        .sd-grid,
        .sd-compare {
          grid-template-columns: repeat(2, minmax(0, 1fr));
        }
        .sd-bento {
          grid-template-columns: repeat(3, minmax(0, 1fr));
        }
        .sd-bento > .sd-span-2 {
          grid-column: span 2;
        }
        .sd-bento > .sd-span-all {
          grid-column: 1 / -1;
        }
        .sd-split {
          grid-template-columns: minmax(0, 2fr) minmax(0, 1fr);
          align-items: start;
        }
        .sd-wide {
          display: block;
        }
        .sd-mobile {
          display: none;
        }
      }
      @media (prefers-reduced-motion: reduce) {
        *,
        *::before,
        *::after {
          animation-duration: 0.01ms !important;
          animation-delay: 0ms !important;
          transition-duration: 0.01ms !important;
          scroll-behavior: auto !important;
        }
      }
    </style>
  </head>
  <body>
    <main class="sd-page">
      <header>
        <h1>Specific answer, not a cover page</h1>
        <p class="sd-narrow">A concise conclusion or explanation of the central question.</p>
      </header>
      <section id="mechanism">
        <h2>What explains the result</h2>
        <!-- Insert chosen primary figure or comparison, evidence, and disclosure here. -->
      </section>
      <!-- Add only sections, sources, and interactions needed for this answer. -->
    </main>
  </body>
</html>
```

## Composition notes

Do not make every section a bordered card; reserve surfaces for meaningful grouping, figures,
comparisons and controls. Use the heading/section rhythm for natural reading order. Opening screen
should present the main answer and its principal evidence as space permits, not a decorative header.
Standalone SVGs use unique marker IDs and viewBox, with flexible sizing. If separate narrow/wide
figures are required, preserve equivalent facts in both. Native controls and JavaScript can extend
the base; keep all state in memory.

Use a shared light palette while varying the internal structure and weight of components. Flat
groups suit dense data; a thin semantic edge can distinguish a finding; a shallow shadow can lift a
self-contained card. A large value or figure may occupy a wide cell, while related supporting facts
occupy smaller cells. Do not apply every treatment at once or use accents with no meaning. Use
.sd-compact for denser groups rather than reducing meaningful text to tiny sizes. Keep normal body
text comfortable; shorter labels and better organization are more effective than tiny print.
