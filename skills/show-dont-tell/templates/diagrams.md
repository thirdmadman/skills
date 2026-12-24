# Diagram patterns

Use with base.md. Prefer flexible HTML for labeled process nodes and grouped architecture; use SVG
for genuine spatial relationships. Draw the mechanism, not just category names. All examples are
shape/structure demonstrations, not facts.

## CSS

```css
.sd-flow {
  display: grid;
  gap: var(--s2);
  grid-template-columns: minmax(0, 1fr);
  align-items: stretch;
  margin: 0;
}
.sd-node {
  min-width: 0;
  padding: var(--s3);
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--r1);
  text-align: center;
}
.sd-node strong {
  display: block;
}
.sd-node p {
  font-size: 0.875rem;
  color: var(--muted);
  margin-top: 0.25rem;
}
.sd-node--focus {
  border-color: var(--accent);
  background: var(--accent-soft);
}
.sd-connector {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 0.2rem;
  color: var(--muted);
  font-size: 0.875rem;
  min-width: 0;
}
.sd-connector svg {
  display: block;
  width: 1.4rem;
  height: 1.4rem;
  flex: none;
  color: var(--accent);
}
.sd-layer {
  background: var(--surface);
  border: 1px solid var(--border);
  padding: var(--s3);
  border-radius: var(--r2);
}
.sd-layer > * + * {
  margin-block-start: var(--s2);
}
.sd-tree {
  display: grid;
  justify-items: stretch;
  gap: var(--s2);
}
.sd-tree > .sd-node {
  justify-self: stretch;
}
.sd-tree .sd-grid {
  width: 100%;
}
.sd-timeline {
  list-style: none;
  margin: 0;
  padding: 0 0 0 0.6rem;
  border-left: 2px solid var(--border);
}
.sd-timeline > li {
  position: relative;
  padding: 0 0 var(--s4) var(--s4);
  max-width: none;
  margin: 0;
}
.sd-timeline > li:last-child {
  padding-bottom: 0;
}
.sd-timeline > li::before {
  position: absolute;
  content: "";
  width: 0.65rem;
  height: 0.65rem;
  border-radius: 50%;
  left: -0.99rem;
  top: 0.4rem;
  background: var(--accent);
  border: 2px solid var(--surface);
}
.sd-timeline time {
  display: block;
  font-size: 0.875rem;
  color: var(--muted);
  font-variant-numeric: tabular-nums;
}
.sd-svg {
  width: 100%;
  height: auto;
  display: block;
  max-width: 32rem;
  margin-inline: auto;
}
.sd-svg text {
  font-family: var(--body);
  fill: var(--text);
}
@media (min-width: 48rem) {
  .sd-flow--three {
    grid-template-columns:
      minmax(0, 1fr) minmax(4rem, 0.5fr) minmax(0, 1fr) minmax(4rem, 0.5fr)
      minmax(0, 1fr);
  }
  .sd-flow--three .sd-connector svg {
    transform: rotate(-90deg);
  }
  .sd-tree > .sd-node {
    justify-self: center;
    width: min(100%, 18rem);
  }
}
```

## Process and flow

Vertical on a phone, horizontal on a wider screen. Use verb labels rather than unexplained arrows,
never hide an important branch. Reflow to vertical if node text would become too compressed. Add or
remove nodes and matching columns according to the actual mechanism; the three-node grid is only an
example.

```html
<figure>
  <div class="sd-flow sd-flow--three">
    <div class="sd-node">
      <strong>Client</strong>
      <p>Creates a request</p>
    </div>
    <div class="sd-connector">
      <span>Sends request</span
      ><svg viewBox="0 0 24 24" aria-hidden="true">
        <path
          d="M12 3v16m-6-6 6 6 6-6"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
          stroke-linecap="round"
          stroke-linejoin="round"
        />
      </svg>
    </div>
    <div class="sd-node sd-node--focus">
      <strong>API</strong>
      <p>Validates input</p>
    </div>
    <div class="sd-connector">
      <span>Queries data</span
      ><svg viewBox="0 0 24 24" aria-hidden="true">
        <path
          d="M12 3v16m-6-6 6 6 6-6"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
          stroke-linecap="round"
          stroke-linejoin="round"
        />
      </svg>
    </div>
    <div class="sd-node">
      <strong>Storage</strong>
      <p>Returns records</p>
    </div>
  </div>
  <figcaption>Example flow of an incoming request; API validation is emphasized.</figcaption>
</figure>
```

## Timeline

Use chronological order, explicit dates or labels, and show the distinction between planned and
actual. Equal gaps here indicate ordering, not equal elapsed times.

```html
<figure>
  <ol class="sd-timeline">
    <li>
      <time datetime="2026-01-01">1 Jan</time><strong>Baseline collected</strong>
      <p>Record the existing state.</p>
    </li>
    <li>
      <time datetime="2026-01-08">8 Jan</time><strong>Change introduced</strong>
      <p>Explain the change.</p>
    </li>
    <li>
      <time datetime="2026-01-20">20 Jan (planned)</time><strong>Review</strong>
      <p>State the planned evaluation.</p>
    </li>
  </ol>
  <figcaption>Illustrative timeline, ordered by date, not time-scaled.</figcaption>
</figure>
```

## Hierarchies and layered architecture

Use grouping panels when hierarchy/containment is the actual relation. For dependencies across
nodes, add explicitly labeled connectors or an explanatory relation list; don't imply edges solely
from proximity. Mobile layout stacks into a traceable reading order.

```html
<figure class="sd-tree">
  <div class="sd-node sd-node--focus">
    <strong>Service boundary</strong>
    <p>Contains these two modules</p>
  </div>
  <div class="sd-connector">
    <span>Contains</span
    ><svg viewBox="0 0 24 24" aria-hidden="true">
      <path d="M12 3v16m-6-6 6 6 6-6" fill="none" stroke="currentColor" stroke-width="2" />
    </svg>
  </div>
  <div class="sd-grid">
    <div class="sd-layer">
      <h3>Module A</h3>
      <div class="sd-node">Responsibility A</div>
    </div>
    <div class="sd-layer">
      <h3>Module B</h3>
      <div class="sd-node">Responsibility B</div>
    </div>
  </div>
  <figcaption>Illustrative containment hierarchy, not a data-flow diagram.</figcaption>
</figure>
```

## Inline SVG relation sketch

Use a mobile-suitable vertical drawing for small diagrams. Keep labels short and visible. Use unique
marker IDs throughout the whole HTML including alternate versions. If the spatial relationship
requires a wide drawing, use independent wide/narrow layouts with equivalent facts or an isolated
scroll area with readable text; don't scale blindly. Inline SVG is markup, not a foreign script.

```html
<figure class="sd-surface">
  <svg
    class="sd-svg"
    viewBox="0 0 240 200"
    role="img"
    aria-label="A queue sends one job to a worker"
  >
    <title>Queue and worker relationship</title>
    <defs>
      <marker
        id="queue-arrow-1"
        markerWidth="7"
        markerHeight="7"
        refX="6"
        refY="3.5"
        orient="auto"
        markerUnits="strokeWidth"
      >
        <path d="M0 0L7 3.5 0 7Z" fill="var(--accent)" />
      </marker>
    </defs>
    <rect
      x="28"
      y="10"
      width="184"
      height="58"
      rx="7"
      fill="var(--accent-soft)"
      stroke="var(--accent)"
    />
    <text x="120" y="29" font-size="13" text-anchor="middle" font-weight="650">Queue</text>
    <g fill="var(--surface)" stroke="var(--accent)">
      <rect x="70" y="39" width="26" height="16" rx="3" />
      <rect x="107" y="39" width="26" height="16" rx="3" />
      <rect x="144" y="39" width="26" height="16" rx="3" />
    </g>
    <path
      d="M120 68V128"
      fill="none"
      stroke="var(--accent)"
      stroke-width="2"
      marker-end="url(#queue-arrow-1)"
    />
    <text x="128" y="98" font-size="12">Sends job</text>
    <rect
      x="46"
      y="133"
      width="148"
      height="48"
      rx="7"
      fill="var(--surface)"
      stroke="var(--border)"
    />
    <text x="120" y="162" font-size="14" text-anchor="middle" font-weight="650">Worker</text>
  </svg>
  <figcaption>Illustration: a queued job is delivered to a worker.</figcaption>
</figure>
```

## Custom diagrams

Invent a new form when it conveys the mechanism better. Use a labeled shape for the actual thing
(e.g. queue slots, time window, data field), compare the changed edge or state rather than merely
changing color, and keep a caption near it. For functional animation, keep an explicit play/step
control if it helps; don't hide final information or animate indefinitely. Do not treat an animation
as a quantitative simulation unless explicitly requested and backed by defined rules.
