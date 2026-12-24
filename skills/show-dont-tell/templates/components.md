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

## CSS

```css
.sd-takeaway {
  background: var(--accent-soft);
  border: 1px solid var(--border);
  border-radius: var(--r2);
  padding: var(--s4);
}
.sd-takeaway > * + * {
  margin-top: var(--s2);
}
.sd-callout {
  padding: var(--s3) var(--s4);
  border: 1px solid var(--border);
  border-radius: var(--r1);
  background: var(--surface);
}
.sd-callout[data-status="ok"] {
  background: var(--ok-soft);
  border-color: var(--ok);
}
.sd-callout[data-status="warn"] {
  background: var(--warn-soft);
  border-color: var(--warn);
}
.sd-callout[data-status="risk"] {
  background: var(--risk-soft);
  border-color: var(--risk);
}
.sd-status {
  display: inline-block;
  max-width: 100%;
  padding: 0.15rem 0.5rem;
  border-radius: var(--r1);
  background: var(--accent-soft);
  color: var(--accent);
  font-size: 0.875rem;
  font-weight: 650;
}
.sd-status[data-status="ok"] {
  background: var(--ok-soft);
  color: var(--ok);
}
.sd-status[data-status="warn"] {
  background: var(--warn-soft);
  color: var(--warn);
}
.sd-status[data-status="risk"] {
  background: var(--risk-soft);
  color: var(--risk);
}
.sd-metric {
  background: var(--surface);
  padding: var(--s3);
  border: 1px solid var(--border);
  border-radius: var(--r2);
  min-width: 0;
}
.sd-metric dt {
  font-size: 0.875rem;
  color: var(--muted);
}
.sd-metric dd {
  font-size: clamp(1.5rem, 4vw, 2rem);
  font-variant-numeric: tabular-nums;
  font-weight: 720;
  line-height: 1.2;
  margin-block: 0.25rem;
}
.sd-metric dd.sd-metric-context {
  font-size: 0.875rem;
  color: var(--muted);
  font-weight: 400;
  line-height: 1.5;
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
  padding: var(--s3) var(--s4);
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
.sd-table {
  border-collapse: collapse;
  width: 100%;
  background: var(--surface);
  text-align: left;
  font-size: 0.9375rem;
}
.sd-table caption {
  text-align: left;
  padding: 0.5rem 0;
  color: var(--muted);
  font-size: 0.875rem;
}
.sd-table th,
.sd-table td {
  vertical-align: top;
  padding: 0.65rem 0.75rem;
  border-bottom: 1px solid var(--border);
  overflow-wrap: anywhere;
}
.sd-table th {
  background: var(--accent-soft);
  font-weight: 650;
}
.sd-table .sd-cell-num {
  text-align: right;
  font-variant-numeric: tabular-nums;
  white-space: nowrap;
}
.sd-table--wide {
  min-width: 34rem;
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
Use visible callouts for material caveats; never fold them away.

```html
<div class="sd-takeaway">
  <h2>The central conclusion</h2>
  <p>Explain the result and the most important condition in one or two sentences.</p>
</div>
<aside class="sd-callout" data-status="warn">
  <strong>Important limitation</strong>
  <p>State what the evidence cannot establish.</p>
</aside>
```

## Key metrics

Use measured values only, with units, period, denominator or benchmark as appropriate. Only use
status color for known semantic significance. This example is invented to illustrate structure, not
data to reuse.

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
for many metrics. Mobile stacks without changing meaning.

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

For genuine multi-column data, keep a table, not one long card per row. Use a bounded scroller when
wide, and provide important comparisons above it. The wide modifier is optional and should be used
only when the data needs it.

```html
<p class="sd-small">Scroll horizontally if the full table is wider than the screen.</p>
<div class="sd-scroll" tabindex="0">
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
        <td><span class="sd-status" data-status="ok">Confirmed</span></td>
      </tr>
      <tr>
        <th scope="row">Monitoring</th>
        <td>Coverage incomplete</td>
        <td><span class="sd-status" data-status="warn">Partial</span></td>
      </tr>
    </tbody>
  </table>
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
