# Base document and design system

Start from this shell. Set the actual document language, title, heading and content. Replace the
sample section; omit unused filler and optional TOC. Insert the CSS snippets for chosen
components/charts/diagrams in the same style block and their HTML in the body. Do not link to the
Markdown, add runtime imports, or include the example content in a real deliverable.

The palette and tokens are the shared identity. Use system fonts, 15–16px body text, 13px secondary
text, compact titles, a clear blue accent, muted borders and small radii. Use status colors only
when they have meaning, with text. Preserve this identity when designing custom visuals; chart
series may use additional distinguishable colors from the scale, with direct labels. Use larger type
where content needs it. Default to light only.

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
        --accent: #075985;
        --accent-soft: #e6eff8;
        --accent-mark: #0369a1;
        --accent-line: #0369a1;
        --neutral: #475569;
        --neutral-soft: #eef2f6;
        --neutral-line: #cbd5e1;
        --neutral-mark: #64748b;
        --ok: #166534;
        --ok-soft: #e5f3eb;
        --ok-line: #16a34a;
        --ok-mark: #15803d;
        --warn: #92400e;
        --warn-soft: #fff2d8;
        --warn-line: #d97706;
        --warn-mark: #b45309;
        --action: #9a3412;
        --action-soft: #ffedd5;
        --action-line: #ea580c;
        --action-mark: #c2410c;
        --risk: #991b1b;
        --risk-soft: #fcebec;
        --risk-line: #dc2626;
        --risk-mark: #b91c1c;
        --surface-muted: #e9eef4;
        --shadow-card: 0 1px 2px rgb(24 34 48 / 5%);
        --series-2: #15803d;
        --series-3: #b45309;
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
      [data-status="neutral"] {
        --tone: var(--neutral);
        --tone-soft: var(--neutral-soft);
        --tone-line: var(--neutral-line);
        --tone-mark: var(--neutral-mark);
      }
      [data-status="info"] {
        --tone: var(--accent);
        --tone-soft: var(--accent-soft);
        --tone-line: var(--accent-line);
        --tone-mark: var(--accent-mark);
      }
      [data-status="ok"] {
        --tone: var(--ok);
        --tone-soft: var(--ok-soft);
        --tone-line: var(--ok-line);
        --tone-mark: var(--ok-mark);
      }
      [data-status="warn"] {
        --tone: var(--warn);
        --tone-soft: var(--warn-soft);
        --tone-line: var(--warn-line);
        --tone-mark: var(--warn-mark);
      }
      [data-status="action"] {
        --tone: var(--action);
        --tone-soft: var(--action-soft);
        --tone-line: var(--action-line);
        --tone-mark: var(--action-mark);
      }
      [data-status="risk"] {
        --tone: var(--risk);
        --tone-soft: var(--risk-soft);
        --tone-line: var(--risk-line);
        --tone-mark: var(--risk-mark);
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
        font: 400 0.9375rem/1.55 var(--body);
        overflow-wrap: break-word;
      }
      .sd-page {
        max-width: 70rem;
        margin-inline: auto;
        padding: 1.25rem 1rem 3rem;
      }
      .sd-page > * + * {
        margin-block-start: var(--s5);
      }
      .sd-page
        section:not(
          .sd-grid,
          .sd-compare,
          .sd-metrics,
          .sd-stack,
          .sd-auto-grid,
          .sd-bento,
          .sd-split,
          .sd-findings,
          .sd-option-grid,
          .sd-state-summary
        )
        > *
        + *,
      .sd-page header > * + * {
        margin-block-start: var(--s3);
      }
      h1,
      h2,
      h3,
      h4,
      h5,
      h6,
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
      h3,
      h4,
      h5,
      h6 {
        line-height: 1.3;
        text-wrap: pretty;
        font-weight: 700;
      }
      h1 {
        font-size: clamp(1.5rem, 3vw, 1.875rem);
        letter-spacing: -0.018em;
      }
      h2 {
        font-size: clamp(1.125rem, 2vw, 1.25rem);
        letter-spacing: -0.012em;
      }
      h3 {
        font-size: 1rem;
      }
      h4,
      h5,
      h6 {
        font-size: 0.875rem;
      }
      .sd-section-title {
        padding-bottom: 0.5rem;
        border-bottom: 1px solid var(--border);
      }
      p,
      li {
        max-width: 75ch;
      }
      ul,
      ol {
        padding-inline-start: 1.35rem;
        margin-block: 0;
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
        color: var(--text);
        border: 1px solid var(--border);
        padding: 0.06em 0.25em;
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
      strong,
      b {
        font-weight: 650;
      }
      .sd-key {
        color: var(--accent);
        font-weight: 700;
      }
      .sd-meta {
        color: var(--muted);
        font-size: 0.8125rem;
        line-height: 1.45;
      }
      .sd-highlight {
        background: var(--accent-soft);
        color: var(--accent);
        padding: 0.05em 0.25em;
        border-radius: 3px;
        font-weight: 600;
      }
      .sd-small,
      figcaption {
        font-size: 0.8125rem;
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
        display: flex;
        flex-wrap: wrap;
        container-type: inline-size;
        gap: var(--s3);
      }
      .sd-metrics > * {
        flex: 1 1 min(100%, 8rem);
      }
      /* Five items: prefer 3 + 2 over 4 + 1 at intermediate component widths. */
      @container (min-width: 29rem) and (max-width: 43rem) {
        .sd-metrics:has(> :nth-child(5):last-child) > * {
          flex-basis: max(8rem, 26%);
        }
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
        font-size: clamp(1.5rem, 3vw, 2rem);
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
          padding: 1.75rem 1.25rem 3rem;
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

## Semantic color and emphasis

Use the data-status roles on components that support them. Keep foreground text dark enough on its
pale surface; use vivid mark colors for chart marks and timeline dots, not for entire paragraphs.

| Role    | Meaning                                                            | Foreground / fill    |
| ------- | ------------------------------------------------------------------ | -------------------- |
| neutral | ordinary event, unknown, informational label with no special state | slate / pale slate   |
| info    | relevant change, transient observation, monitoring                 | blue / pale blue     |
| ok      | verified healthy, resolved, or successful                          | green / pale green   |
| warn    | uncertainty, verification, caution                                 | amber / pale amber   |
| action  | outstanding work or action required                                | orange / pale orange |
| risk    | actual failure, danger, or significant negative outcome            | red / pale red       |

Use var(--tone), var(--tone-soft), var(--tone-line) and var(--tone-mark) on the corresponding
components, with a neutral or accent fallback. A neutral commit is not automatically a success, and
an outstanding task is not automatically a failure. Distinguish an incident's original severity from
its current disposition when using both across charts and status labels.

Use normal weight for sentences. Reserve strong for a short fact, value or key phrase, .sd-key for a
meaningful inline label (such as Cause or Next), inline code for real identifiers, and .sd-highlight
for an occasional short phrase where background emphasis genuinely helps. Use .sd-meta for dates,
scope and compact supporting context. Do not set an entire explanation in bold.
