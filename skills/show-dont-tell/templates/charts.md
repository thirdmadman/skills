# Chart patterns

Use with base.md. These are small dependency-free HTML/CSS/SVG building blocks. All sample numbers
are illustrative; replace with supported data, labels, units, scaling, source and caption. If there
are no numbers, do not fabricate a graph. Use [visualization.md](../references/visualization.md) for
choosing a form.

## CSS (copy only needed rules)

```css
.sd-chart {
  min-width: 0;
  padding: var(--s4);
  border: 1px solid var(--border);
  border-radius: var(--r2);
  background: var(--surface);
}
.sd-chart > * + * {
  margin-block-start: var(--s3);
}
.sd-bars {
  display: grid;
  gap: var(--s3);
}
.sd-bar-row {
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto;
  gap: 0.25rem 0.5rem;
  align-items: center;
  min-width: 0;
}
.sd-bar-row .sd-bar-track {
  grid-column: 1/-1;
}
.sd-bar-value {
  font-weight: 650;
  font-variant-numeric: tabular-nums;
  text-align: right;
}
.sd-bar-track {
  height: 1rem;
  background: var(--accent-soft);
  border-radius: 3px;
  overflow: hidden;
}
.sd-bar-fill {
  height: 100%;
  width: calc(var(--v) * 1%);
  background: var(--series, var(--accent));
  border-radius: 3px;
}
.sd-lineplot {
  display: block;
  width: 100%;
  max-width: 25rem;
  margin-inline: auto;
}
.sd-axis {
  fill: var(--muted);
  font: 13px var(--body);
}
.sd-axis-line {
  stroke: var(--border);
  stroke-width: 1;
}
.sd-line {
  fill: none;
  stroke: var(--accent);
  stroke-width: 2.5;
  stroke-linecap: round;
  stroke-linejoin: round;
}
.sd-dot {
  fill: var(--accent);
  stroke: var(--surface);
  stroke-width: 1.5;
}
.sd-stackbar {
  display: flex;
  width: 100%;
  min-width: 0;
  min-height: 1.5rem;
  gap: 0;
  border-radius: var(--r1);
  overflow: hidden;
}
.sd-stackbar > span {
  flex: 0 0 calc(var(--v) * 1%);
  background: var(--series, var(--accent));
}
.sd-legend {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem 1rem;
  list-style: none;
  padding: 0;
  margin: 0;
  font-size: 0.875rem;
}
.sd-legend li {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  margin: 0;
}
.sd-swatch {
  width: 0.8rem;
  height: 0.8rem;
  background: var(--series, var(--accent));
  border-radius: 2px;
  flex-shrink: 0;
}
.sd-matrix {
  border-collapse: collapse;
  width: 100%;
  text-align: center;
  font-size: 0.875rem;
}
.sd-matrix th,
.sd-matrix td {
  border: 1px solid var(--border);
  padding: 0.5rem;
  overflow-wrap: anywhere;
}
.sd-matrix th {
  font-weight: 650;
  background: var(--bg);
}
.sd-matrix [data-level="low"] {
  background: var(--ok-soft);
  color: var(--ok);
}
.sd-matrix [data-level="medium"] {
  background: var(--warn-soft);
  color: var(--warn);
}
.sd-matrix [data-level="high"] {
  background: var(--risk-soft);
  color: var(--risk);
}
@media (min-width: 48rem) {
  .sd-bar-row {
    grid-template-columns: minmax(6rem, 1fr) minmax(0, 2fr) auto;
  }
  .sd-bar-row .sd-bar-track {
    grid-column: 2;
    grid-row: 1;
  }
  .sd-bar-row .sd-bar-value {
    grid-column: 3;
    grid-row: 1;
  }
}
```

## Horizontal bars (rank or comparison)

Each --v is a number from 0 to 100 equal to value/maxAxis * 100. Use one common, meaningful scale
starting at zero. Percentages use 100 as maxAxis; counts may use a round upper bound. For signed
quantities, use a diverging plot with a shared zero line instead of clamping negative values to
zero. Use direct labels and exact values. The CSS-only normalized-size technique is inspired by
Charts.css.

```html
<figure class="sd-chart">
  <h3>Request volume per service</h3>
  <p class="sd-small">Illustrative example; common scale: 0–100 requests.</p>
  <div class="sd-bars">
    <div class="sd-bar-row">
      <span>Service A</span><span class="sd-bar-value">80</span>
      <div class="sd-bar-track"><div class="sd-bar-fill" style="--v:80"></div></div>
    </div>
    <div class="sd-bar-row">
      <span>Service B</span><span class="sd-bar-value">45</span>
      <div class="sd-bar-track"><div class="sd-bar-fill" style="--v:45"></div></div>
    </div>
    <div class="sd-bar-row">
      <span>Service C</span><span class="sd-bar-value">20</span>
      <div class="sd-bar-track"><div class="sd-bar-fill" style="--v:20"></div></div>
    </div>
  </div>
  <figcaption>Service A has the largest volume in this illustrative comparison.</figcaption>
</figure>
```

## Line chart (trend)

Use SVG for its continuous shared coordinate system. Keep the default drawing compact; on a narrow
screen reduce tick count rather than shrink labels. For x in [0, n-1], map evenly spaced samples to
x = 36 + 186*x/(n-1), only if times really are evenly spaced. For y in [0,100], map to 150 -
120*y/100. For irregular times use actual timestamps in the transformation. This example has five
evenly spaced values 20, 40, 30, 60, 80. Draw gaps for missing values. Adjust axes, scale, ticks,
and coordinates together. Include a data summary/table if precise reading is important. If more
complex, create a fit-for-purpose SVG, not a distorted version of this fixture.

```html
<figure class="sd-chart">
  <h3>Value rises across five periods</h3>
  <p class="sd-small">Illustrative values, units: requests.</p>
  <svg class="sd-lineplot" viewBox="0 0 240 185" role="img" aria-label="Values 20, 40, 30, 60, 80">
    <title>Requests over five periods</title>
    <g class="sd-axis-line">
      <path d="M36 30H222 M36 90H222 M36 150H222" />
      <path d="M36 30V150" />
    </g>
    <g class="sd-axis" text-anchor="end">
      <text x="30" y="34">100</text>
      <text x="30" y="94">50</text>
      <text x="30" y="154">0</text>
    </g>
    <path class="sd-line" d="M36 126 L82.5 102 L129 114 L175.5 78 L222 54" />
    <g class="sd-dot">
      <circle cx="36" cy="126" r="4" />
      <circle cx="82.5" cy="102" r="4" />
      <circle cx="129" cy="114" r="4" />
      <circle cx="175.5" cy="78" r="4" />
      <circle cx="222" cy="54" r="4" />
    </g>
    <g class="sd-axis" text-anchor="middle">
      <text x="36" y="173">P1</text>
      <text x="82.5" y="173">P2</text>
      <text x="129" y="173">P3</text>
      <text x="175.5" y="173">P4</text>
      <text x="222" y="173">P5</text>
    </g>
  </svg>
  <figcaption>20 → 80 requests, with a dip during period 3 (illustrative).</figcaption>
</figure>
```

The compact 240-unit viewBox is sized for a narrow page with frame padding. If a more detailed plot
would shrink labels below the desired size, reduce frame padding, reduce the number of ticks, place
labels in surrounding HTML, use a distinct narrow layout, or provide a bounded scroller. A viewBox
alone does not guarantee readability. To avoid overly large labels at desktop size, limit the width
of the compact plot or supply a specifically designed wide variant.

## Proportions

Use a shared 100% scale for parts of the same whole. Display labels and exact values in a wrapped
legend outside the bar. If the whole is unknown, use bars or textual categories instead.

```html
<figure class="sd-chart">
  <h3>Share of total responses</h3>
  <div class="sd-stackbar" role="img" aria-label="Successful 70%, retried 20%, failed 10%">
    <span style="--v:70;--series:var(--ok)"></span>
    <span style="--v:20;--series:var(--warn)"></span>
    <span style="--v:10;--series:var(--risk)"></span>
  </div>
  <ul class="sd-legend">
    <li><span class="sd-swatch" style="--series:var(--ok)"></span>Successful 70%</li>
    <li><span class="sd-swatch" style="--series:var(--warn)"></span>Retried 20%</li>
    <li><span class="sd-swatch" style="--series:var(--risk)"></span>Failed 10%</li>
  </ul>
  <figcaption>Illustrative distribution; denominator: all responses.</figcaption>
</figure>
```

## Matrix / categorical heatmap

Label both dimensions and use a real legend or explicit text in each cell; distinguish unknown
rather than silently assign a category. For large matrices use a local scroll wrapper and a visible
takeaway. Colors here represent ordinal categories, not measured quantities.

```html
<figure class="sd-chart">
  <h3>Illustrative risk categories</h3>
  <div class="sd-scroll" tabindex="0">
    <table class="sd-matrix">
      <thead>
        <tr>
          <th scope="col">Area</th>
          <th scope="col">Current</th>
          <th scope="col">Proposed</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <th scope="row">Reliability</th>
          <td data-level="high">High</td>
          <td data-level="low">Low</td>
        </tr>
        <tr>
          <th scope="row">Maintenance</th>
          <td data-level="medium">Medium</td>
          <td data-level="medium">Medium</td>
        </tr>
      </tbody>
    </table>
  </div>
  <figcaption>Ordinal qualitative categories; not numeric risk estimates.</figcaption>
</figure>
```

Use a different scale or numeric labels for true measured heatmaps. Do not use severity colors for
arbitrary series where no semantic ordering exists.
