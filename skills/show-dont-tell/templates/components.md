# Information components

Use with base.md. Copy the relevant rules from the CSS block and the matching markup, replacing
illustrative values, headings, IDs and copy. The examples are independent; display only relevant
components and keep content in the user's language. IDs must be unique within the result. Sources
and explanations are not placeholders to display.

## Contents

1. CSS
2. Takeaway and callouts
3. Key metrics
4. Disclosures
5. Comparison and before/after
6. Tables
7. Sources, TOC
8. Optional navigation controls
9. Metric variations: trend, progress, radial and before/after
10. Finding, status and evidence cards
11. Aligned feature cards and Do/Don't panels
12. Status summaries and action lists
13. Claim and evidence / misconception patterns

## CSS

```css
.sd-takeaway {
  background: var(--surface);
  border: 1px solid var(--border);
  border-inline-start: 3px solid var(--accent-line);
  border-radius: var(--r1);
  padding: 0.65rem 0.85rem;
  font-size: 0.9375rem;
}
.sd-takeaway[data-status] {
  background: var(--tone-soft, var(--surface));
  border-color: var(--tone-line, var(--border));
  color: var(--tone, var(--text));
}
.sd-takeaway > * + * {
  margin-top: 0.25rem;
}
.sd-callout {
  padding: 0.6rem 0.75rem;
  border: 1px solid var(--border);
  border-radius: var(--r1);
  background: var(--surface);
  font-size: 0.875rem;
  line-height: 1.45;
}
.sd-callout[data-status] {
  background: var(--tone-soft, var(--surface));
  border-color: var(--tone-line, var(--border));
  color: var(--tone, var(--text));
}
.sd-callout--quiet {
  background: transparent;
  border: 0;
  border-inline-start: 3px solid var(--tone-line, var(--border));
  color: var(--text);
}
.sd-callout.sd-callout--quiet[data-status] {
  background: transparent;
  border-color: var(--tone-line, var(--border));
  color: var(--text);
}
.sd-callout > * + * {
  margin-top: 0.25rem;
}
.sd-status {
  display: inline-block;
  max-width: 100%;
  min-width: 0;
  padding: 0.2rem 0.55rem;
  border: 1px solid var(--tone-line, var(--neutral-line));
  border-radius: 6px;
  background: var(--tone-soft, var(--neutral-soft));
  color: var(--tone, var(--neutral));
  font-size: 0.75rem;
  line-height: 1.25;
  font-weight: 700;
  letter-spacing: 0.015em;
  vertical-align: middle;
  overflow-wrap: break-word;
  word-break: normal;
  white-space: normal;
}
.sd-status--pill {
  border-radius: 0.8rem;
}
.sd-metric {
  display: flex;
  flex-direction: column;
  background: var(--surface);
  padding: 0.8rem 0.75rem;
  border: 1px solid var(--border);
  border-radius: var(--r2);
  box-shadow: var(--shadow-card);
  min-width: 0;
  text-align: center;
}
.sd-metric dt {
  font-size: 0.8125rem;
  color: var(--muted);
}
.sd-metric dd {
  font-size: clamp(1.5rem, 4vw, 1.875rem);
  font-variant-numeric: tabular-nums;
  font-weight: 720;
  line-height: 1.15;
  margin-block: 0.25rem;
}
.sd-metric dd:not(.sd-metric-context) {
  order: -1;
}
.sd-metric dd.sd-metric-context {
  font-size: 0.8125rem;
  color: var(--muted);
  font-weight: 400;
  line-height: 1.4;
  margin-bottom: 0;
}
.sd-disclosure {
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--r1);
  min-width: 0;
}
.sd-disclosure > summary {
  cursor: pointer;
  min-height: 44px;
  padding: 0.65rem 0.85rem;
  font-size: 0.875rem;
  font-weight: 650;
  line-height: 1.4;
  overflow-wrap: anywhere;
}
.sd-disclosure[open] > summary {
  border-bottom: 1px solid var(--border);
}
.sd-disclosure__body {
  padding: var(--s4);
  min-width: 0;
}
.sd-disclosure__body > * + * {
  margin-top: var(--s3);
}
.sd-panel-label {
  color: var(--muted);
  font-size: 0.875rem;
  font-weight: 650;
}
.sd-pair-value {
  font-size: 1.5rem;
  font-weight: 700;
  font-variant-numeric: tabular-nums;
}
.sd-table-wrap {
  border: 1px solid var(--border);
  border-radius: var(--r2);
  background: var(--surface);
}
.sd-table {
  border-collapse: collapse;
  width: 100%;
  background: var(--surface);
  text-align: left;
  font-size: 0.875rem;
}
.sd-table caption {
  text-align: left;
  padding: 0.6rem 0.75rem;
  color: var(--muted);
  font-size: 0.8125rem;
}
.sd-table th,
.sd-table td {
  vertical-align: top;
  padding: 0.65rem 0.75rem;
  border-bottom: 1px solid var(--border);
  overflow-wrap: break-word;
}
.sd-table thead th {
  background: var(--surface-muted);
  color: var(--muted);
  font-size: 0.8125rem;
  font-weight: 700;
}
.sd-table tbody th {
  background: var(--surface);
  color: var(--text);
  font-weight: 650;
}
.sd-table tbody tr:last-child > * {
  border-bottom: 0;
}
.sd-table .sd-cell-num {
  text-align: right;
  font-variant-numeric: tabular-nums;
  white-space: nowrap;
}
.sd-table .sd-cell-status {
  min-width: 9rem;
}
.sd-table .sd-cell-id {
  white-space: nowrap;
}
.sd-table--wide {
  min-width: 44rem;
}
.sd-board {
  border: 1px solid var(--border);
  border-radius: var(--r2);
  background: var(--surface);
  container-type: inline-size;
}
.sd-board-row {
  display: grid;
  gap: 0.3rem 0.75rem;
  grid-template-columns: minmax(0, 1fr);
  align-items: start;
  padding: 0.7rem 0.85rem;
  font-size: 0.875rem;
}
.sd-board-row > * {
  min-width: 0;
}
.sd-board-row + .sd-board-row {
  border-top: 1px solid var(--border);
}
.sd-board-row .sd-board-name {
  font-weight: 650;
}
.sd-board-row .sd-board-action {
  font-weight: 400;
}
@container (min-width: 42rem) {
  .sd-board-row {
    grid-template-columns: minmax(0, 1.2fr) minmax(0, 0.8fr) minmax(0, 1.5fr);
    align-items: center;
  }
}
.sd-toc ul {
  display: flex;
  flex-wrap: wrap;
  gap: 0.25rem 0.75rem;
  padding: 0;
  list-style: none;
}
.sd-toc li {
  margin: 0;
}
.sd-toc a {
  display: inline-flex;
  align-items: center;
  min-height: 44px;
}
.sd-sources li {
  font-size: 0.875rem;
}
.sd-switch {
  display: flex;
  flex-wrap: wrap;
  gap: var(--s2);
}
```

## Takeaway and callouts

Use the takeaway for a substantive conclusion, not a second title or a permanent decorative banner.
Use visible callouts for material caveats; never fold them away. Keep background-tinted callouts for
a truly salient result or critical warning. For an ordinary limitation use the quiet callout, inline
note or adjacent caption. Do not let routine caveats compete with the primary chart.

```html
<div class="sd-takeaway">
  <h2>The central conclusion</h2>
  <p>Explain the result and the most important condition in one or two sentences.</p>
</div>
<aside class="sd-callout sd-callout--quiet" data-status="warn">
  <strong>Important limitation</strong>
  <p>State what the evidence cannot establish.</p>
</aside>
```

## Key metrics

A metric strip is optional. Give a card only to a decision-relevant measured value; move dates,
scope, retention rules and other context into a short shared metadata line when they are not metrics
being compared. Keep labels and qualifiers compact. A chart compares values; a KPI may repeat a
central value to make its significance immediately clear. Prefer complementary context over a
repeated explanation. The base uses flexible rows with a balanced five-card layout at intermediate
widths. Other card counts can wrap without stranded empty columns; adapt the composition if a final
row looks disproportionate. The values below are illustrative.

```html
<dl class="sd-metrics">
  <div class="sd-metric">
    <dt>Median response time</dt>
    <dd>180 ms</dd>
    <dd class="sd-metric-context">During the measured period</dd>
  </div>
  <div class="sd-metric">
    <dt>Requests measured</dt>
    <dd>1,200</dd>
    <dd class="sd-metric-context">Same period and scope</dd>
  </div>
</dl>
```

## Native disclosures

Use independent blocks by default, so readers can compare two open details. Group by a common name
only when mutually exclusive disclosure is genuinely desirable. No mandatory JavaScript. Do not hide
major caveats or decisions.

```html
<details class="sd-disclosure">
  <summary>Evidence behind the finding</summary>
  <div class="sd-disclosure__body">
    <p>Explain the evidence, assumptions and relevant context.</p>
    <pre><code>Example escaped diagnostic excerpt</code></pre>
  </div>
</details>
```

## Comparison and before/after

Keep identical categories in identical order; make differences explicit. Use a table or aligned bars
for many metrics. Mobile stacks without changing meaning. The minimal pair below is a fallback for
very short qualitative differences. For a substantive decision, use the aligned feature,
before/after, or trade-off patterns further down, instead of two prose-heavy cards.

```html
<div class="sd-compare">
  <article class="sd-surface">
    <h3>Current approach</h3>
    <p>Mechanism, benefit, trade-off.</p>
  </article>
  <article class="sd-surface">
    <h3>Proposed approach</h3>
    <p>Mechanism, benefit, trade-off.</p>
  </article>
</div>
<div class="sd-compare">
  <article class="sd-surface">
    <p class="sd-panel-label">Before</p>
    <p class="sd-pair-value">840 ms</p>
    <p class="sd-small">Same workload</p>
  </article>
  <article class="sd-surface">
    <p class="sd-panel-label">After</p>
    <p class="sd-pair-value">120 ms</p>
    <p class="sd-small">Same workload</p>
  </article>
</div>
<p>Illustrative data: 720 ms less latency under the stated comparison conditions.</p>
```

## Information table and status labels

For genuine multi-column data, keep a table, not one long card per row. For status/action summaries
with just a few fields, prefer the responsive board pattern below, which stacks on phones without a
horizontal scroll. Use compact status labels such as Verify, Cleanup or Closed; put nuance in the
action field. Never put a sentence in a pill. Use .sd-cell-status for the status column and
.sd-cell-id for short identifiers. Use a bounded scroller for wide tables and provide important
comparisons above it. Always use a `div` as the scroll container for a table, never a paragraph. The
wide modifier is optional and should be used only when the data needs it.

```html
<p class="sd-small">Scroll horizontally if the full table is wider than the screen.</p>
<div class="sd-scroll sd-table-wrap" tabindex="0">
  <table class="sd-table sd-table--wide">
    <caption>
      Example audit summary
    </caption>
    <thead>
      <tr>
        <th scope="col">Area</th>
        <th scope="col">Finding</th>
        <th scope="col">Status</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <th scope="row">Logging</th>
        <td>Errors recorded</td>
        <td class="sd-cell-status">
          <span class="sd-status sd-status--pill" data-status="ok">Confirmed</span>
        </td>
      </tr>
      <tr>
        <th scope="row">Monitoring</th>
        <td>Coverage incomplete</td>
        <td class="sd-cell-status">
          <span class="sd-status sd-status--pill" data-status="warn">Partial</span>
        </td>
      </tr>
    </tbody>
  </table>
</div>
```

For a small status board, this alternative uses the same component family and status labels, with
each row readable as a unit on any screen. Keep headings and labels descriptive.

```html
<div class="sd-board" aria-label="Illustrative findings">
  <div class="sd-board-row">
    <div>
      <div class="sd-board-name">Deployment check</div>
      <p class="sd-meta">Service A · latest build</p>
    </div>
    <div><span class="sd-status sd-status--pill" data-status="warn">Verify</span></div>
    <p class="sd-board-action">Confirm the running version.</p>
  </div>
  <div class="sd-board-row">
    <div>
      <div class="sd-board-name">Data cleanup</div>
      <p class="sd-meta">Old records only</p>
    </div>
    <div><span class="sd-status sd-status--pill" data-status="action">Open work</span></div>
    <p class="sd-board-action">Review the affected records.</p>
  </div>
  <div class="sd-board-row">
    <div><div class="sd-board-name">Transient observation</div></div>
    <div><span class="sd-status sd-status--pill" data-status="info">Monitor</span></div>
    <p class="sd-board-action">No change required unless it repeats.</p>
  </div>
</div>
```

## Visible sources and compact navigation

Use real source identifiers, path or title, section/date where helpful. The reference href may point
to the final sources, a real authorized local path, or a verified external source. Do not invent
links; omit the href when unavailable. Place sources at the end, not inside a default-closed
disclosure. Use TOC only for long pages. Adjust anchor targets to actual sections.

```html
<details class="sd-disclosure sd-toc">
  <summary>Contents</summary>
  <nav class="sd-disclosure__body" aria-label="Contents">
    <ul>
      <li><a href="#mechanism">Mechanism</a></li>
      <li><a href="#evidence">Evidence</a></li>
      <li><a href="#sources">Sources</a></li>
    </ul>
  </nav>
</details>
<!-- Insert something like this directly beside the supported claim: -->
<p>Observed finding. <a href="#source-1">[1]</a></p>
<!-- At the end: -->
<section id="sources" class="sd-sources">
  <h2>Sources</h2>
  <ol>
    <li id="source-1">
      <cite>Actual source title or file path</cite> — relevant location and date, if known.
    </li>
  </ol>
</section>
```

## Optional navigation controls (not computation)

For a comparison where showing all panels would overload the user, use an inline switch. Use unique
IDs and match controls to panels; add the script after markup; the script only changes presentation.
The example uses enhancement: without JS both panels are visible. Expose substantive caveats outside
the switched panels. Do not add controls if static comparison is clearer.

```html
<div class="sd-switch" id="mode-switch" hidden>
  <button type="button" data-panel="mode-a" aria-pressed="true">Current</button>
  <button type="button" data-panel="mode-b" aria-pressed="false">Proposed</button>
</div>
<div id="mode-a" class="sd-surface">
  <h3>Current</h3>
  <p>Relevant information.</p>
</div>
<div id="mode-b" class="sd-surface">
  <h3>Proposed</h3>
  <p>Relevant information.</p>
</div>
<script>
  (() => {
    const group = document.getElementById("mode-switch");
    const buttons = Array.from(group.querySelectorAll("button[data-panel]"));
    const panels = buttons.map((b) => document.getElementById(b.dataset.panel));
    if (!panels.every(Boolean)) return;
    function select(index) {
      buttons.forEach((b, i) => b.setAttribute("aria-pressed", String(i === index)));
      panels.forEach((p, i) => (p.hidden = i !== index));
    }
    buttons.forEach((b, i) => b.addEventListener("click", () => select(i)));
    select(0);
    group.hidden = false;
  })();
</script>
```

## Metric variations

Choose from these distinct arrangements according to the type of evidence. Do not turn arbitrary
observations into metrics. Show the value, unit, denominator or comparison period when relevant. Use
the same scale for any sparklines compared visually. A trend arrow is a direction, not automatically
good or bad: select its semantic color based on the actual outcome.

### CSS for metric variants

```css
.sd-kpi {
  display: grid;
  gap: var(--s2);
  align-content: start;
  min-width: 0;
}
.sd-kpi strong.sd-emphasis {
  display: block;
}
.sd-kpi-label {
  font-size: 0.9375rem;
  color: var(--muted);
  font-weight: 600;
}
.sd-delta {
  color: var(--muted);
  font-weight: 650;
  font-size: 0.875rem;
}
.sd-delta[data-status="ok"] {
  color: var(--ok);
}
.sd-delta[data-status="risk"] {
  color: var(--risk);
}
.sd-spark {
  display: block;
  width: 100%;
  height: 3.25rem;
}
.sd-progress {
  width: 100%;
  height: 0.625rem;
  background: var(--surface-muted);
  overflow: hidden;
  border-radius: 999px;
}
.sd-progress > span {
  display: block;
  width: clamp(0%, var(--progress), 100%);
  height: 100%;
  background: var(--accent);
}
.sd-ring-row {
  display: grid;
  grid-template-columns: 4.5rem minmax(0, 1fr);
  align-items: center;
  gap: var(--s3);
}
.sd-ring {
  display: block;
  width: 100%;
  height: auto;
}
.sd-ring text {
  fill: var(--text);
  font: 700 16px var(--body);
}
.sd-change-pair {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
  gap: var(--s2);
}
.sd-change-pair > div {
  min-width: 0;
}
.sd-change-pair > div + div {
  border-inline-start: 1px solid var(--border);
  padding-inline-start: var(--s3);
}
.sd-change-pair strong {
  display: block;
  font-size: clamp(1.25rem, 3vw, 2rem);
  line-height: 1.2;
  font-variant-numeric: tabular-nums;
}
.sd-change-pair .sd-old {
  color: var(--muted);
}
```

### KPI with change and sparkline

A sparkline adds trend shape to a headline number; provide actual values and time period in the
caption or nearby disclosure. Do not invent a trend from a single measurement. The following data
and shapes are illustrative, not reusable observations.

```html
<article class="sd-surface sd-surface--raised sd-compact sd-kpi">
  <h3 class="sd-kpi-label">Median latency</h3>
  <div class="sd-cluster">
    <strong class="sd-emphasis">124 ms</strong>
    <span class="sd-delta" data-status="ok">↓ 38%</span>
  </div>
  <svg
    class="sd-spark"
    viewBox="0 0 200 52"
    preserveAspectRatio="none"
    role="img"
    aria-label="Daily median latency: 200, 185, 190, 156, 170, 124 milliseconds"
  >
    <path d="M0 8L40 15L80 12L120 29L160 22L200 46V52H0Z" fill="var(--ok-soft)" />
    <path
      d="M0 8L40 15L80 12L120 29L160 22L200 46"
      stroke="var(--ok)"
      stroke-width="2"
      fill="none"
      vector-effect="non-scaling-stroke"
    />
  </svg>
  <p class="sd-small">200 → 124 ms over six daily measurements (illustrative).</p>
</article>
```

### Progress with denominator

Use for completion toward a known total, not for subjective health or an arbitrary score.

```html
<article class="sd-surface sd-surface--raised sd-compact sd-kpi">
  <h3 class="sd-kpi-label">Migration progress</h3>
  <div class="sd-cluster">
    <strong class="sd-emphasis">75%</strong>
    <span class="sd-small">9 of 12 tasks</span>
  </div>
  <div
    class="sd-progress"
    role="progressbar"
    aria-label="Migration completion"
    aria-valuemin="0"
    aria-valuemax="100"
    aria-valuenow="75"
  >
    <span style="--progress: 75%"></span>
  </div>
  <p class="sd-small">3 tasks remaining (illustrative).</p>
</article>
```

### Radial fraction card

Use a circle for a bounded fraction with a known denominator. The SVG pathLength of 100 makes the
dash lengths percentages; update the number, dash length, accessible label and denominator together.
Use a linear bar instead when the card is narrow or precise comparisons matter.

```html
<article class="sd-surface sd-kpi">
  <h3 class="sd-kpi-label">Storage used</h3>
  <div class="sd-ring-row">
    <svg class="sd-ring" viewBox="0 0 80 80" role="img" aria-label="64 percent used">
      <circle cx="40" cy="40" r="31" stroke="var(--surface-muted)" stroke-width="8" fill="none" />
      <circle
        cx="40"
        cy="40"
        r="31"
        pathLength="100"
        stroke="var(--accent)"
        stroke-width="8"
        fill="none"
        stroke-dasharray="64 36"
        transform="rotate(-90 40 40)"
      />
      <text x="40" y="45" text-anchor="middle">64%</text>
    </svg>
    <div>
      <strong>320 GB of 500 GB</strong>
      <p class="sd-small">180 GB remaining (illustrative).</p>
    </div>
  </div>
</article>
```

### Compact before/after

Use one surface for one matched comparison. Make the change explicit, not merely two large values.
Use equal conditions and units.

```html
<article class="sd-surface sd-kpi">
  <h3 class="sd-kpi-label">Latency after caching</h3>
  <div class="sd-change-pair">
    <div><span class="sd-small">Before</span><strong class="sd-old">840 ms</strong></div>
    <div><span class="sd-small">After</span><strong>120 ms</strong></div>
  </div>
  <p class="sd-delta" data-status="ok">720 ms less per request</p>
  <p class="sd-small">Same workload; illustrative comparison.</p>
</article>
```

## Finding, status and evidence cards

A finding card is a small composition, not a paragraph with a border. Use .sd-findings as the parent
for comparable cards so they sit side by side only when their actual width allows it. Use .sd-facts
for short atomic values; never place prose, explanations or multi-sentence paragraphs in a
definition-list value. Use .sd-explain with inline semantic labels for such material. A count such
as "48 of 50" belongs in a fact row; a sentence explaining why requests wait belongs in prose.
Values are normal weight by default; mark only key numbers or short phrases with strong. Put the
result in the title or status; use independent fact rows for discrete attributes, a focused callout
for an exception, and a disclosure for long rationale or logs. A card may omit any of these parts.
Keep key meaning visible: a specific finding, its effect or decision, and relevant next action. Move
supporting file paths, hashes, commit references, long traces, commands and full reasoning into the
disclosure unless directly needed for understanding or action. A card is not the default container
for every fact. Prefer a neutral edge; use a status badge or focused callout for semantic color.

```css
.sd-findings {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 28rem), 1fr));
  align-items: start;
  gap: 0.9rem;
}
.sd-findings > * {
  min-width: 0;
}
.sd-finding {
  display: grid;
  align-content: start;
  gap: 0.65rem;
  padding: 1rem;
  border: 1px solid var(--border);
  border-radius: 12px;
  box-shadow: var(--shadow-card);
  font-size: 0.875rem;
}
.sd-finding > * {
  margin-block-start: 0;
  min-width: 0;
}
.sd-finding-head {
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  justify-content: flex-start;
  gap: 0.35rem 0.5rem;
}
.sd-finding-head h3 {
  font-size: 1rem;
  flex: 0 1 auto;
  min-width: 0;
}
.sd-facts {
  display: grid;
  gap: 0;
  font-size: 0.875rem;
}
.sd-facts > div {
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  gap: 0.125rem 0.5rem;
  padding: 0.3rem 0;
}
.sd-facts > div + div {
  border-top: 1px solid var(--border);
}
.sd-facts dt {
  color: var(--muted);
  flex: 0 1 6rem;
  min-width: 0;
}
.sd-facts dd {
  font-weight: 400;
  flex: 1 1 9rem;
  min-width: 0;
}
.sd-explain {
  display: grid;
  gap: 0.5rem;
  font-size: 0.875rem;
  line-height: 1.55;
}
.sd-explain p {
  max-width: none;
}
.sd-explain .sd-key {
  margin-inline-end: 0.2em;
}
.sd-evidence-strip {
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: var(--s2);
}
.sd-evidence-strip > div {
  background: var(--surface-muted);
  border-radius: var(--r1);
  padding: var(--s3);
  min-width: 0;
}
.sd-evidence-strip strong {
  display: block;
}
@media (min-width: 36rem) {
  .sd-evidence-strip {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }
}
```

```html
<article class="sd-surface sd-finding" data-status="warn">
  <div class="sd-finding-head">
    <h3>Database capacity approaching its limit</h3>
    <span class="sd-status sd-status--pill" data-status="warn">Needs review</span>
  </div>
  <p class="sd-small">Illustrative finding · last measurement</p>
  <dl class="sd-facts">
    <div>
      <dt>Connections</dt>
      <dd><strong>48 of 50</strong></dd>
    </div>
  </dl>
  <div class="sd-explain">
    <p><span class="sd-key">Impact:</span> Requests wait for a connection; cause not confirmed.</p>
    <p><span class="sd-key">Next:</span> Inspect slow queries before changing pool limits.</p>
  </div>
  <details class="sd-disclosure">
    <summary>Diagnostic evidence</summary>
    <div class="sd-disclosure__body">
      <p>Illustrative supporting observation; replace with a real trace and source.</p>
    </div>
  </details>
</article>
```

### Evidence strip

Separate the observation, interpretation and action visually. Do not use a status color to give an
unconfirmed hypothesis the appearance of verified evidence.

```html
<div class="sd-evidence-strip">
  <div>
    <span class="sd-small">Observed</span><strong>Repeated retries</strong>
    <p class="sd-small">Trace shows three attempts.</p>
  </div>
  <div>
    <span class="sd-small">Hypothesis</span><strong>Timeout too short</strong>
    <p class="sd-small">Not yet confirmed.</p>
  </div>
  <div>
    <span class="sd-small">Check</span><strong>Compare durations</strong>
    <p class="sd-small">Inspect the upstream span.</p>
  </div>
</div>
```

### Narrative finding variant

Use this variant for explanations, diagnoses or reasoning. Highlights should identify a short
phrase, not the entire paragraph. Put a full trace or long rationale in a disclosure.

```html
<div class="sd-findings">
  <article class="sd-surface sd-finding">
    <div class="sd-finding-head">
      <h3>Requests slowed down</h3>
      <span class="sd-status sd-status--pill" data-status="warn">Verify</span>
    </div>
    <p class="sd-meta">Illustrative observation · last measurement</p>
    <div class="sd-explain">
      <p>
        <span class="sd-key">Observed:</span> Requests wait for a connection when the pool reaches
        <strong>48 of 50</strong>.
      </p>
      <p>
        <span class="sd-key">Hypothesis:</span> Slow queries may hold connections longer. The trace
        in <code>query.log</code> could confirm this.
      </p>
      <p><span class="sd-key">Next:</span> Inspect query duration before changing pool settings.</p>
    </div>
    <details class="sd-disclosure">
      <summary>Supporting trace</summary>
      <div class="sd-disclosure__body"><p>Replace with actual supporting evidence.</p></div>
    </details>
  </article>
  <article class="sd-surface sd-finding">
    <div class="sd-finding-head">
      <h3>Old records remain</h3>
      <span class="sd-status sd-status--pill" data-status="action">Cleanup</span>
    </div>
    <p class="sd-meta">Illustrative finding</p>
    <div class="sd-explain">
      <p>
        <span class="sd-key">Cause:</span> The change prevents new records with an empty key, but
        does not remove existing ones.
      </p>
      <p><span class="sd-key">Next:</span> Review the affected records.</p>
    </div>
  </article>
</div>
```

## Aligned feature cards and Do/Don't panels

The feature-card markup also uses .sd-facts from the finding-card CSS above. Plain Do/Don't panels
can be copied independently.

Trade-offs are a different structure from generic comparisons. Use two compact lists for distinct
recommended and discouraged actions, or a criterion-aligned comparison for choices. Only use red and
green when they encode a meaningful judgement, not merely two unrelated alternatives.

```css
.sd-action-pair {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 13rem), 1fr));
  align-items: start;
  gap: 0.625rem;
}
.sd-action-pair > div {
  min-width: 0;
  padding: 0.65rem 0.75rem;
  border: 1px solid var(--border);
  border-radius: 8px;
  font-size: 0.875rem;
}
.sd-action-pair .sd-do {
  background: var(--ok-soft);
  border-color: var(--ok-line);
}
.sd-action-pair .sd-dont {
  background: var(--risk-soft);
  border-color: var(--risk-line);
}
.sd-do h3,
.sd-do h4,
.sd-dont h3,
.sd-dont h4 {
  margin: 0 0 0.4rem;
  font-size: 0.8125rem;
  line-height: 1.3;
  font-weight: 700;
}
.sd-do h3,
.sd-do h4 {
  color: var(--ok);
}
.sd-dont h3,
.sd-dont h4 {
  color: var(--risk);
}
.sd-action-pair ul {
  margin: 0;
  padding-inline-start: 1.1rem;
  font-size: 0.875rem;
  line-height: 1.5;
}
.sd-action-pair li + li {
  margin-top: 0.25rem;
}
.sd-option-grid {
  display: grid;
  gap: var(--s3);
  grid-template-columns: minmax(0, 1fr);
}
.sd-option {
  display: grid;
  align-content: start;
  gap: var(--s2);
  min-width: 0;
}
.sd-option > * {
  margin: 0;
}
.sd-option[data-preferred="true"] {
  border-color: var(--accent);
  border-top: 3px solid var(--accent);
}
.sd-option .sd-facts {
  font-size: 0.875rem;
}
@media (min-width: 40rem) {
  .sd-option-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}
```

### Do / Don't

```html
<div class="sd-action-pair">
  <div class="sd-do">
    <h3>✓ Do</h3>
    <ul>
      <li>Measure before changing settings.</li>
      <li>Keep a rollback path.</li>
    </ul>
  </div>
  <div class="sd-dont">
    <h3>✕ Don't</h3>
    <ul>
      <li>Change unrelated settings.</li>
      <li>Treat a guess as a finding.</li>
    </ul>
  </div>
</div>
```

### Choice cards with a shared comparison structure

Keep the same keys, order and comparable values. For extensive criteria, use a single aligned table
instead. Recommendation is conditional, based on the stated requirements.

```html
<div class="sd-option-grid">
  <article class="sd-surface sd-option" data-preferred="true">
    <div class="sd-cluster">
      <h3>Repair existing system</h3>
      <span class="sd-status">Preferred for this case</span>
    </div>
    <p class="sd-small">When the problem is isolated.</p>
    <dl class="sd-facts">
      <div>
        <dt>Effort</dt>
        <dd>Smaller change</dd>
      </div>
      <div>
        <dt>Risk</dt>
        <dd>Existing constraints remain</dd>
      </div>
      <div>
        <dt>Best fit</dt>
        <dd>Localized defect</dd>
      </div>
    </dl>
  </article>
  <article class="sd-surface sd-option">
    <h3>Replace subsystem</h3>
    <p class="sd-small">When its constraints prevent a repair.</p>
    <dl class="sd-facts">
      <div>
        <dt>Effort</dt>
        <dd>Larger change</dd>
      </div>
      <div>
        <dt>Risk</dt>
        <dd>Migration and regressions</dd>
      </div>
      <div>
        <dt>Best fit</dt>
        <dd>Structural limitation</dd>
      </div>
    </dl>
  </article>
</div>
```

## Status summaries and action lists

Group entries by their real state, with direct labels and optional counts. Distinguish completed
work, open work and things intentionally left unchanged. Never turn this static summary into an
inert button or fake checkbox. A functional checklist can use native inputs if the user needs it.

```css
.sd-state-summary {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 13rem), 1fr));
  gap: var(--s3);
}
.sd-state-summary article {
  min-width: 0;
  border-top: 3px solid var(--accent);
}
.sd-state-summary article[data-status="ok"] {
  border-top-color: var(--ok-line);
}
.sd-state-summary article[data-status="warn"] {
  border-top-color: var(--warn-line);
}
.sd-state-summary ul {
  padding: 0;
  list-style: none;
  font-size: 0.9375rem;
}
.sd-state-summary li {
  padding: var(--s2) 0;
  border-top: 1px solid var(--border);
  margin: 0;
}
.sd-tasklist {
  list-style: none;
  margin: 0;
  padding: 0;
}
.sd-tasklist li {
  display: grid;
  grid-template-columns: auto minmax(0, 1fr);
  align-items: start;
  column-gap: var(--s3);
  padding: var(--s3) 0;
  max-width: none;
  margin: 0;
}
.sd-tasklist li + li {
  border-top: 1px solid var(--border);
}
.sd-tasklist .sd-task-marker {
  width: 1.5rem;
  height: 1.5rem;
  border-radius: 50%;
  background: var(--surface-muted);
  color: var(--muted);
  display: grid;
  place-items: center;
  font-weight: 700;
}
.sd-tasklist .sd-task-marker[data-status="ok"] {
  background: var(--ok-soft);
  color: var(--ok);
}
```

```html
<div class="sd-state-summary">
  <article class="sd-surface sd-compact" data-status="ok">
    <h3>Completed</h3>
    <strong class="sd-emphasis">2</strong>
    <ul>
      <li>Baseline recorded</li>
      <li>Fix merged</li>
    </ul>
  </article>
  <article class="sd-surface sd-compact" data-status="warn">
    <h3>Open work</h3>
    <strong class="sd-emphasis">1</strong>
    <ul>
      <li>Confirm deployment</li>
    </ul>
  </article>
  <article class="sd-surface sd-compact">
    <h3>Leave unchanged</h3>
    <strong class="sd-emphasis">1</strong>
    <ul>
      <li>Stable monitoring rule</li>
    </ul>
  </article>
</div>
```

```html
<ol class="sd-tasklist">
  <li>
    <span class="sd-task-marker" data-status="ok" aria-hidden="true">✓</span>
    <div>
      <strong>Record baseline · Done</strong>
      <p class="sd-small">Capture the conditions before the change.</p>
    </div>
  </li>
  <li>
    <span class="sd-task-marker" aria-hidden="true">2</span>
    <div>
      <strong>Verify deployment · Next</strong>
      <p class="sd-small">Confirm the active version, then repeat the measurement.</p>
    </div>
  </li>
</ol>
```

## Claim and evidence / misconception patterns

Use the .sd-facts styles from finding cards for fact rows and .sd-action-pair from the Do/Don't
section for the misconception pair. Omit either if the information does not need it.

For qualitative subjects, group a short claim beside its supporting illustration or evidence. This
works for science, research, historical explanations, product decisions and technical topics. Use
the shared layout and existing status/label styles; do not manufacture metrics.

```html
<article class="sd-surface sd-split">
  <div>
    <h3>Cold air does not inherently contain more water</h3>
    <p class="sd-small">The important distinction is absolute versus relative humidity.</p>
    <!-- Insert a labeled comparison or annotated figure that demonstrates the distinction. -->
  </div>
  <div class="sd-surface sd-surface--flat">
    <strong>Key distinction</strong>
    <dl class="sd-facts">
      <div>
        <dt>Absolute</dt>
        <dd>Actual water vapor in the air</dd>
      </div>
      <div>
        <dt>Relative</dt>
        <dd>Fraction of saturation at a given temperature</dd>
      </div>
    </dl>
    <details class="sd-disclosure">
      <summary>Why temperature matters</summary>
      <div class="sd-disclosure__body">
        <p>Explain the relationship and cite the actual evidence in a generated page.</p>
      </div>
    </details>
  </div>
</article>
```

Use a side-by-side misconception pair only when the incorrect claim must be distinguished from the
correct explanation. Label them explicitly, and place the correction at least as prominently as the
misconception.

```html
<div class="sd-action-pair">
  <div class="sd-dont">
    <h3>Misconception</h3>
    <p>Relative humidity measures a fixed amount of water.</p>
  </div>
  <div class="sd-do">
    <h3>Correction</h3>
    <p>Relative humidity depends on temperature and the amount of vapor.</p>
  </div>
</div>
```
