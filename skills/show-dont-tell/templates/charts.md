# Chart patterns

Use with base.md. These are small dependency-free HTML/CSS/SVG building blocks. All sample numbers
are illustrative; replace with supported data, labels, units, scaling, source and caption. If there
are no numbers, do not fabricate a graph. Use [visualization.md](../references/visualization.md) for
choosing a form.

## Contents

- Horizontal bars, line chart, proportions and matrix
- Column chart
- Donut chart
- Dot and range plot
- Diverging bars
- Bullet chart
- Compact inline bars and chart annotations

## CSS (copy only needed rules)

```css
.sd-chart {
  min-width: 0;
  padding: 0.85rem;
  border: 1px solid var(--border);
  border-radius: var(--r2);
  background: var(--surface);
}
.sd-chart--plain {
  padding: 0;
  border: 0;
  background: transparent;
}
.sd-chart > * + * {
  margin-block-start: 0.65rem;
}
.sd-bars {
  --bar-value-width: 3rem;
  display: grid;
  gap: 0.65rem;
  container-type: inline-size;
}
.sd-bar-row {
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto;
  gap: 0.25rem 0.5rem;
  align-items: center;
  min-width: 0;
  font-size: 0.875rem;
}
.sd-bar-row > * {
  min-width: 0;
}
.sd-bar-row .sd-bar-track {
  grid-column: 1 / -1;
}
.sd-bar-value {
  font-weight: 700;
  font-variant-numeric: tabular-nums;
  text-align: right;
  white-space: nowrap;
}
.sd-bar-track {
  height: 1.375rem;
  background: var(--surface-muted);
  border-radius: 5px;
  overflow: hidden;
}
.sd-bar-fill {
  height: 100%;
  width: calc(var(--v) * 1%);
  background: var(--series, var(--tone-mark, var(--accent-mark)));
  border-radius: 5px;
}
.sd-bar-label {
  font-weight: 600;
}
.sd-bar-label .sd-meta {
  display: block;
  font-weight: 400;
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
  stroke: var(--accent-mark);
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
  background: var(--series, var(--tone-mark, var(--accent-mark)));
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
  display: grid;
  grid-template-columns: auto minmax(0, 1fr);
  align-items: start;
  gap: 0.4rem;
  max-width: 100%;
  min-width: 0;
  margin: 0;
}
.sd-legend li > span:not(.sd-swatch) {
  min-width: 0;
  overflow-wrap: anywhere;
}
.sd-legend .sd-swatch {
  margin-top: 0.3em;
}
.sd-swatch {
  width: 0.8rem;
  height: 0.8rem;
  background: var(--series, var(--tone-mark, var(--accent-mark)));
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
@container (min-width: 30rem) {
  .sd-bar-row {
    grid-template-columns: minmax(8rem, 1fr) minmax(0, 2.5fr) var(--bar-value-width);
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
zero. Use direct labels and exact values. All rows share the same track start and length; if value
labels need more room, set --bar-value-width once on their shared .sd-bars container. For a single
measured series use one consistent color. When the bars also represent a documented independent
category or state (such as original severity or disposition), use data-status on each fill to encode
that secondary dimension. Label the meaning alongside the marks; color is not a substitute for the
labels. Never color a bar red only because its value is larger. The CSS-only normalized-size
technique is inspired by Charts.css.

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
legend outside the bar. Each legend item has exactly two children: the color swatch and one text
wrapper containing the label, value, optional description and any inline formatting. If the whole is
unknown, use bars or textual categories instead.

```html
<figure class="sd-chart">
  <h3>Share of total responses</h3>
  <div class="sd-stackbar" role="img" aria-label="Successful 70%, retried 20%, failed 10%">
    <span style="--v:70;--series:var(--ok)"></span>
    <span style="--v:20;--series:var(--warn)"></span>
    <span style="--v:10;--series:var(--risk)"></span>
  </div>
  <ul class="sd-legend">
    <li>
      <span class="sd-swatch" style="--series:var(--ok)"></span
      ><span><strong>Successful</strong> 70%</span>
    </li>
    <li><span class="sd-swatch" style="--series:var(--warn)"></span><span>Retried 20%</span></li>
    <li><span class="sd-swatch" style="--series:var(--risk)"></span><span>Failed 10%</span></li>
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

## Column chart

Use columns for discrete, preferably ordered periods or short category labels. Use a common zero
baseline. Choose horizontal bars for longer labels. Give numbers as text outside the marks so they
stay readable for small and zero values. Here the scale is 0–100 and each column height is its value
as a percentage of the common maximum; all values are illustrative.

```css
.sd-columns {
  display: grid;
  grid-auto-flow: column;
  grid-auto-columns: minmax(0, 1fr);
  gap: var(--s2);
  align-items: end;
}
.sd-column {
  display: grid;
  grid-template-rows: 1.5rem 8rem auto;
  gap: 0.25rem;
  text-align: center;
  min-width: 0;
  font-size: 0.875rem;
}
.sd-column-value {
  font-variant-numeric: tabular-nums;
  font-weight: 700;
}
.sd-column-track {
  display: flex;
  align-items: flex-end;
  border-bottom: 1px solid var(--border);
  background: repeating-linear-gradient(
    to top,
    transparent 0 calc(25% - 1px),
    var(--border) calc(25% - 1px) 25%
  );
}
.sd-column-fill {
  width: min(100%, 3rem);
  margin-inline: auto;
  height: calc(var(--v) * 1%);
  border-radius: 4px 4px 0 0;
  background: var(--series, var(--tone-mark, var(--accent-mark)));
}
```

```html
<figure class="sd-chart">
  <h3>Weekly requests</h3>
  <p class="sd-small">Illustrative · 0–100 requests, equal time periods.</p>
  <div class="sd-columns">
    <div class="sd-column">
      <span class="sd-column-value">25</span>
      <div class="sd-column-track"><div class="sd-column-fill" style="--v:25"></div></div>
      <span>W1</span>
    </div>
    <div class="sd-column">
      <span class="sd-column-value">50</span>
      <div class="sd-column-track"><div class="sd-column-fill" style="--v:50"></div></div>
      <span>W2</span>
    </div>
    <div class="sd-column">
      <span class="sd-column-value">75</span>
      <div class="sd-column-track"><div class="sd-column-fill" style="--v:75"></div></div>
      <span>W3</span>
    </div>
    <div class="sd-column">
      <span class="sd-column-value">100</span>
      <div class="sd-column-track"><div class="sd-column-fill" style="--v:100"></div></div>
      <span>W4</span>
    </div>
  </div>
  <figcaption>In this example, requests quadrupled from W1 to W4.</figcaption>
</figure>
```

For many categories, use responsive small multiples or horizontal bars rather than crowding the
columns into a narrow device. If you add multiple series, use shared scales and a visible legend.

## Donut chart

An alternative to a stacked bar for a small number of parts of a whole. Use a visible total and
adjacent labels; avoid disconnected tiny slices. Each interval in the conic gradient must match the
cumulative percentages exactly. The chart works without JavaScript or external assets. Use the
legend CSS from the first chart section along with this pattern.

```css
.sd-donut-layout {
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  align-items: center;
  gap: var(--s3);
}
.sd-donut {
  width: min(100%, 10rem);
  aspect-ratio: 1;
  border-radius: 50%;
  margin-inline: auto;
  display: grid;
  place-items: center;
  background: var(--segments);
}
.sd-donut-hole {
  width: 68%;
  aspect-ratio: 1;
  border-radius: 50%;
  background: var(--surface);
  display: grid;
  align-content: center;
  text-align: center;
}
.sd-donut-hole strong {
  font-size: 1.5rem;
  line-height: 1.15;
}
.sd-donut-hole span {
  font-size: 0.875rem;
  color: var(--muted);
}
.sd-donut-layout .sd-legend {
  display: grid;
  gap: var(--s2);
}
@media (min-width: 36rem) {
  .sd-donut-layout {
    grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
  }
}
```

```html
<figure class="sd-chart">
  <h3>Response outcomes</h3>
  <div class="sd-donut-layout">
    <div
      class="sd-donut"
      style="--segments:conic-gradient(var(--ok) 0% 70%, var(--warn) 70% 90%, var(--risk) 90% 100%)"
      role="img"
      aria-label="Of 100 responses: 70 successful, 20 retried, 10 failed"
    >
      <div class="sd-donut-hole" aria-hidden="true"><strong>100</strong><span>responses</span></div>
    </div>
    <ul class="sd-legend">
      <li>
        <span class="sd-swatch" style="--series:var(--ok)"></span
        ><span><strong>Successful</strong> · 70%</span>
      </li>
      <li>
        <span class="sd-swatch" style="--series:var(--warn)"></span><span>Retried · 20%</span>
      </li>
      <li><span class="sd-swatch" style="--series:var(--risk)"></span><span>Failed · 10%</span></li>
    </ul>
  </div>
  <figcaption>Illustrative data; each response belongs to one of the three categories.</figcaption>
</figure>
```

## Dot and range plot

Use a shared horizontal scale to show observations, before/after points or bounded ranges. Unlike
bars, dots emphasize position rather than magnitude from zero. State both scale ends; each
percentage position is (value - minAxis) / (maxAxis - minAxis) × 100. A range line needs a
meaningful interval, not a fabricated error bar. This example uses a 0–100 ms scale, illustrative
ranges.

```css
.sd-range-plot {
  display: grid;
  gap: var(--s3);
}
.sd-range-item {
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto;
  gap: var(--s2);
  align-items: center;
  min-width: 0;
}
.sd-range-item strong {
  font-variant-numeric: tabular-nums;
}
.sd-range-track {
  grid-column: 1 / -1;
  position: relative;
  height: 1rem;
  margin-inline: 0.4rem;
  background: linear-gradient(var(--border), var(--border)) center / 100% 2px no-repeat;
}
.sd-range-interval {
  position: absolute;
  left: var(--from);
  width: calc(var(--to) - var(--from));
  top: 50%;
  height: 0.3rem;
  background: var(--accent);
  transform: translateY(-50%);
  border-radius: 999px;
}
.sd-range-dot {
  position: absolute;
  left: var(--point);
  top: 50%;
  width: 0.75rem;
  height: 0.75rem;
  border-radius: 50%;
  border: 2px solid var(--surface);
  background: var(--accent);
  box-shadow: 0 0 0 1px var(--accent);
  transform: translate(-50%, -50%);
}
.sd-axis-ends {
  display: flex;
  justify-content: space-between;
  color: var(--muted);
  font-size: 0.875rem;
}
```

```html
<figure class="sd-chart">
  <h3>Observed durations by method</h3>
  <div class="sd-range-plot">
    <div class="sd-range-item">
      <span>Method A</span><strong>20–50 ms</strong>
      <div class="sd-range-track" aria-hidden="true">
        <span class="sd-range-interval" style="--from:20%;--to:50%"></span
        ><span class="sd-range-dot" style="--point:35%"></span>
      </div>
      <p class="sd-small">Median: 35 ms</p>
    </div>
    <div class="sd-range-item">
      <span>Method B</span><strong>35–90 ms</strong>
      <div class="sd-range-track" aria-hidden="true">
        <span class="sd-range-interval" style="--from:35%;--to:90%"></span
        ><span class="sd-range-dot" style="--point:60%"></span>
      </div>
      <p class="sd-small">Median: 60 ms</p>
    </div>
    <div class="sd-axis-ends"><span>0 ms</span><span>100 ms</span></div>
  </div>
  <figcaption>Illustrative minimum–maximum intervals; the dot represents the median.</figcaption>
</figure>
```

For a dot-only comparison, omit the interval span and use one dot with its exact value per row.

## Diverging bars

Show signed changes or deviations around a **shared zero**, with equal positive and negative axis
extent. Set the magnitude percentage relative to the maximum absolute axis value, not the largest
positive bar alone. Use semantic colors only when a sign really represents an outcome.

```css
.sd-diverging {
  display: grid;
  gap: var(--s3);
}
.sd-div-row {
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto;
  gap: var(--s2);
  min-width: 0;
}
.sd-div-row strong {
  font-variant-numeric: tabular-nums;
}
.sd-div-track {
  grid-column: 1 / -1;
  position: relative;
  height: 1.25rem;
  background: var(--surface-muted);
  border-radius: 4px;
}
.sd-div-track::before {
  position: absolute;
  content: "";
  inset-block: 0;
  left: 50%;
  width: 1px;
  background: var(--muted);
}
.sd-div-fill {
  position: absolute;
  height: 70%;
  top: 15%;
  width: calc(var(--magnitude) * 0.5%);
  background: var(--series, var(--tone-mark, var(--accent-mark)));
  border-radius: 2px;
}
.sd-div-fill[data-direction="negative"] {
  right: 50%;
}
.sd-div-fill[data-direction="positive"] {
  left: 50%;
}
.sd-div-axis {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  font-size: 0.875rem;
  color: var(--muted);
}
.sd-div-axis span:nth-child(2) {
  text-align: center;
}
.sd-div-axis span:last-child {
  text-align: end;
}
```

```html
<figure class="sd-chart">
  <h3>Change in processing time</h3>
  <div class="sd-diverging">
    <div class="sd-div-row">
      <span>Parser</span><strong>−30 ms</strong>
      <div class="sd-div-track" aria-hidden="true">
        <div
          class="sd-div-fill"
          data-direction="negative"
          style="--magnitude:60;--series:var(--ok)"
        ></div>
      </div>
    </div>
    <div class="sd-div-row">
      <span>Validation</span><strong>+15 ms</strong>
      <div class="sd-div-track" aria-hidden="true">
        <div
          class="sd-div-fill"
          data-direction="positive"
          style="--magnitude:30;--series:var(--risk)"
        ></div>
      </div>
    </div>
    <div class="sd-div-axis"><span>−50 ms</span><span>0</span><span>+50 ms</span></div>
  </div>
  <figcaption>
    Illustrative changes relative to the same baseline; less processing time is better here.
  </figcaption>
</figure>
```

## Bullet chart

Use the .sd-axis-ends style from the dot/range plot section to label the scale.

Use a compact horizontal benchmark chart when one measurement must be compared to a real target. The
dark bar is the measured value; the vertical marker is the target. The light track represents the
full stated scale, not implicit acceptable performance. Add threshold bands only when their
boundaries are explicitly defined. Do not confuse completion percentage with a target.

```css
.sd-bullet {
  display: grid;
  gap: var(--s2);
}
.sd-bullet-track {
  height: 1.5rem;
  position: relative;
  background: var(--surface-muted);
  border-radius: 3px;
}
.sd-bullet-value {
  position: absolute;
  top: 25%;
  height: 50%;
  width: var(--actual);
  background: var(--accent);
  border-radius: 2px;
}
.sd-bullet-target {
  position: absolute;
  top: 0;
  height: 100%;
  left: var(--target);
  width: 2px;
  background: var(--text);
}
```

```html
<figure class="sd-chart">
  <h3>Test coverage vs. target</h3>
  <div class="sd-bullet">
    <div class="sd-cluster">
      <strong>72% actual</strong><span class="sd-small">85% target</span>
    </div>
    <div class="sd-bullet-track" aria-hidden="true">
      <span class="sd-bullet-value" style="--actual:72%"></span>
      <span class="sd-bullet-target" style="--target:85%"></span>
    </div>
    <div class="sd-axis-ends"><span>0%</span><span>100%</span></div>
  </div>
  <figcaption>13 percentage points below the illustrative target.</figcaption>
</figure>
```

## Compact inline bars and chart annotations

For an audit or short ranking, a single row can carry a name, bar and precise value. Use the
horizontal bar classes from the first section; a card wrapper is optional. Add a brief contextual
label under the category, instead of hiding it at smaller widths. Use the container-sensitive
layout: a bar in a narrow card remains stacked even on a desktop screen.

In this illustrated comparison, the length represents the count; color represents the distinct
current disposition, not the size of the count. Each disposition is labeled in text.

```html
<figure class="sd-chart sd-chart--plain">
  <div class="sd-bars">
    <div class="sd-bar-row">
      <span class="sd-bar-label"
        >Resolved finding<span class="sd-meta">Verified resolution</span></span
      >
      <span class="sd-bar-value">17</span>
      <div class="sd-bar-track">
        <div class="sd-bar-fill" data-status="ok" style="--v:100"></div>
      </div>
    </div>
    <div class="sd-bar-row">
      <span class="sd-bar-label">Failed check<span class="sd-meta">Actual failure</span></span>
      <span class="sd-bar-value">12</span>
      <div class="sd-bar-track">
        <div class="sd-bar-fill" data-status="risk" style="--v:70.588"></div>
      </div>
    </div>
    <div class="sd-bar-row">
      <span class="sd-bar-label">Cleanup<span class="sd-meta">Action required</span></span>
      <span class="sd-bar-value">3</span>
      <div class="sd-bar-track">
        <div class="sd-bar-fill" data-status="action" style="--v:17.647"></div>
      </div>
    </div>
    <div class="sd-bar-row">
      <span class="sd-bar-label"
        >Transient observation<span class="sd-meta">Monitoring only</span></span
      >
      <span class="sd-bar-value">1</span>
      <div class="sd-bar-track">
        <div class="sd-bar-fill" data-status="info" style="--v:5.882"></div>
      </div>
    </div>
  </div>
  <figcaption>Illustrative counts on a common 0–17 scale; colors show disposition.</figcaption>
</figure>
```

Do not impose a minimum width on a quantitative bar to fit an inside label; this distorts small
values. Keep values outside the fill or place them inside only when the full label fits without
altering the true width. If a chart is the primary explanation, let it occupy the broad region of
the page, with small evidence labels or a compact supporting block alongside it. Avoid a redundant
paragraph restating every mark.
