# Diagram patterns

Use with base.md. Prefer flexible HTML for labeled process nodes and grouped architecture; use SVG
for genuine spatial relationships. Draw the mechanism, not just category names. All examples are
shape/structure demonstrations, not facts.

## Contents

- Linear process, timeline, hierarchy and SVG relationship
- Branching decision flow
- Cycle and feedback loop
- Parallel process paths
- Stepper and status timeline
- Two-lane sequence
- Annotated explanation and cutaway

## CSS

```css
.sd-flow {
  display: grid;
  gap: var(--s2);
  grid-template-columns: minmax(0, 1fr);
  align-items: stretch;
  margin: 0;
}
.sd-stages {
  display: grid;
  gap: var(--s2);
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 14rem), 1fr));
  list-style: none;
  padding: 0;
  margin: 0;
}
.sd-stages > li {
  margin: 0;
  max-width: none;
  text-align: start;
}
.sd-stages .sd-stage-label {
  display: block;
  color: var(--muted);
  font-size: 0.8125rem;
}
.sd-node {
  min-width: 0;
  padding: 0.6rem 0.8rem;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--r2);
  text-align: center;
  font-size: 0.875rem;
}
.sd-node > strong {
  display: block;
}
.sd-node p {
  font-size: 0.875rem;
  color: var(--muted);
  margin-top: 0.25rem;
}
.sd-node--focus {
  border-color: var(--accent-line);
  background: var(--accent-soft);
}
.sd-node[data-status] {
  border-color: var(--tone-line, var(--border));
  background: var(--tone-soft, var(--surface));
}
.sd-node[data-status] > strong {
  color: var(--tone, var(--text));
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
  padding: 0 0 0.8rem 0.9rem;
  max-width: none;
  margin: 0;
}
.sd-timeline > li:last-child {
  padding-bottom: 0;
}
.sd-timeline > li::before {
  position: absolute;
  content: "";
  width: 0.75rem;
  height: 0.75rem;
  border-radius: 50%;
  left: calc(-0.6rem - 0.375rem - 1px);
  top: 0.3rem;
  background: var(--tone-mark, var(--neutral-mark));
  border: 2px solid var(--surface);
}
.sd-timeline time {
  display: block;
  font-size: 0.8125rem;
  color: var(--accent);
  font-weight: 650;
  font-variant-numeric: tabular-nums;
}
.sd-timeline > li > p {
  font-size: 0.875rem;
}
.sd-timeline > li > strong {
  font-size: 0.9375rem;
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
example. For a longer sequential mechanism, group meaningful phases in ordered, responsive stage
cards instead of stacking many centered boxes and arrows. Use explicit stage numbers and text
describing transitions; keep arrows for actual dependencies or branches. The stages example below
uses available width without forcing tiny labels or implying parallel execution.

```html
<figure>
  <ol class="sd-stages">
    <li class="sd-node">
      <span class="sd-stage-label">1 · Input</span>
      <strong>Receive request</strong>
      <p>Pass the submitted fields to validation.</p>
    </li>
    <li class="sd-node" data-status="info">
      <span class="sd-stage-label">2 · Check</span>
      <strong>Validate fields</strong>
      <p>Only valid requests continue to storage.</p>
    </li>
    <li class="sd-node">
      <span class="sd-stage-label">3 · Output</span>
      <strong>Store records</strong>
      <p>Return the stored result.</p>
    </li>
  </ol>
  <figcaption>
    Illustrative sequence for valid requests. Invalid requests stop at stage 2.
  </figcaption>
</figure>
```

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

Sort by actual date AND time, including events on the same day. If exact ordering is unknown, group
the events rather than invent a sequence. Use explicit dates or labels and separate planned or
predicted events from actual events. Use neutral dots for ordinary events (including most commits),
blue for a meaningful informational change, red for actual errors, amber for caution or
verification, orange for open work, and green only for a verified successful outcome. Use
data-status from base.md. The text must identify the event type even when the colored dot cannot be
seen. Equal gaps here indicate ordering, not equal elapsed times.

```html
<figure>
  <ol class="sd-timeline">
    <li data-status="neutral">
      <time datetime="2026-01-01">1 Jan</time><strong>Baseline recorded</strong>
      <p class="sd-small">Ordinary observation.</p>
    </li>
    <li data-status="info">
      <time datetime="2026-01-08">8 Jan</time><strong>Change introduced</strong>
      <p class="sd-small">New configuration recorded.</p>
    </li>
    <li data-status="risk">
      <time datetime="2026-01-10">10 Jan</time><strong>Error observed</strong>
      <p class="sd-small">The validation check failed.</p>
    </li>
    <li data-status="warn">
      <time datetime="2026-01-12">12 Jan</time><strong>Verification pending</strong>
      <p class="sd-small">The fix has not been confirmed.</p>
    </li>
    <li data-status="ok">
      <time datetime="2026-01-20">20 Jan</time><strong>Resolution verified</strong>
      <p class="sd-small">Validation passed.</p>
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

## Branching decision flow

Use a decision question plus labeled alternatives, not an unlabeled fan-out. Each path has an
explicit condition and outcome. Use the shared node data-status treatments from the first section to
distinguish a meaningful error, caution, action, success or information state. Keep ordinary nodes
neutral; color should identify a relationship, not simply decorate every box. A flexible HTML layout
reflows from a split on wide screens to independently readable branches on phones. Keep the branch
labels visible in both modes. Show a split only where paths actually diverge and merge only if they
truly reconverge. For longer mechanisms, use a compact stage overview plus a focused branch or
fit-for-purpose SVG. Keep a proposed remedy outside the observed process diagram, or mark it
explicitly as a separate intervention; never connect it to the observed process with an ordinary
flow arrow. If a connection is needed, label it as a proposed change rather than an automatic next
step.

```css
.sd-decision-tree {
  display: grid;
  gap: 0;
  justify-items: center;
  max-width: 52rem;
  margin-inline: auto;
  container-type: inline-size;
}
.sd-decision-tree > .sd-node {
  width: min(100%, 24rem);
}
.sd-decision-point {
  background: var(--accent-soft);
  border: 1px solid var(--accent);
  border-radius: var(--r2);
  padding: var(--s3) var(--s4);
  font-weight: 700;
  text-align: center;
  width: min(100%, 24rem);
}
.sd-branch-grid {
  width: 100%;
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: var(--s3);
}
.sd-branch {
  display: grid;
  justify-items: stretch;
  gap: var(--s2);
  min-width: 0;
  align-content: start;
}
.sd-edge-label {
  font-size: 0.875rem;
  font-weight: 650;
  text-align: center;
  color: var(--muted);
}
.sd-down {
  color: var(--muted);
  text-align: center;
  line-height: 1.2;
  font-size: 1.25rem;
  padding-block: 0.25rem;
}
@container (min-width: 36rem) {
  .sd-branch-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    position: relative;
    padding-top: var(--s3);
  }
  .sd-branch-grid::before {
    content: "";
    position: absolute;
    top: 0.25rem;
    left: 25%;
    right: 25%;
    border-top: 1px solid var(--border);
  }
}
```

```html
<figure class="sd-surface">
  <div class="sd-decision-tree">
    <div class="sd-node"><strong>Receive request</strong></div>
    <div class="sd-down" aria-hidden="true">↓</div>
    <div class="sd-decision-point">Is the request valid?</div>
    <div class="sd-down" aria-hidden="true">↓</div>
    <div class="sd-branch-grid">
      <div class="sd-branch">
        <span class="sd-edge-label">Yes · valid</span>
        <div class="sd-node" data-status="ok">
          <strong>Process request</strong>
          <p>Return the result.</p>
        </div>
      </div>
      <div class="sd-branch">
        <span class="sd-edge-label">No · invalid</span>
        <div class="sd-node" data-status="warn">
          <strong>Reject input</strong>
          <p>Return validation feedback.</p>
        </div>
      </div>
    </div>
  </div>
  <figcaption>
    Illustrative branching control flow. The two routes are mutually exclusive.
  </figcaption>
</figure>
```

## Cycle and feedback loop

Use the shared node CSS at the top of this file and the .sd-down arrow style from the branching
decision flow section.

When the mechanism is genuinely iterative, show the return edge, not just an ordered list. The line
with its label must state what causes another iteration. For a short loop, a vertical stack and a
feedback arc works even at 320 px without reducing text. A spatial SVG is useful for radial cycles;
use it only when the actual relationships are clearer that way.

```css
.sd-cycle {
  max-width: 27rem;
  margin-inline: auto;
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(3.75rem, 0.27fr);
  gap: var(--s2);
  align-items: stretch;
}
.sd-cycle-main {
  display: grid;
  gap: 0;
  min-width: 0;
}
.sd-return-edge {
  min-width: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  border: 2px dashed var(--accent);
  border-inline-start: 0;
  border-radius: 0 var(--r2) var(--r2) 0;
  color: var(--accent);
  font-size: 0.875rem;
  text-align: center;
  padding: var(--s1);
  margin-block: 1rem;
}
.sd-return-edge span:first-child {
  font-size: 1.25rem;
}
```

```html
<figure class="sd-surface">
  <div class="sd-cycle">
    <div class="sd-cycle-main">
      <div class="sd-node">
        <strong>Measure</strong>
        <p>Record the baseline.</p>
      </div>
      <div class="sd-down" aria-hidden="true">↓</div>
      <div class="sd-node sd-node--focus">
        <strong>Adjust</strong>
        <p>Change the relevant parameter.</p>
      </div>
      <div class="sd-down" aria-hidden="true">↓</div>
      <div class="sd-node">
        <strong>Evaluate</strong>
        <p>Compare the new measurement.</p>
      </div>
    </div>
    <div class="sd-return-edge">
      <span aria-hidden="true">↰</span><strong>Repeat if needed</strong>
    </div>
  </div>
  <figcaption>
    Illustrative feedback loop: evaluation leads back to measurement when further adjustment is
    needed.
  </figcaption>
</figure>
```

## Parallel process paths

Use the shared node and connector CSS at the top of this file and the .sd-down arrow style from the
branching decision flow section.

Two or more concurrent activities followed by a join are distinct from mutually exclusive decision
branches. Label the fork and join, and do not imply synchronization when it is absent. Use
independent lanes in source order on mobile. This layout may also hold different perspectives on one
event when explicitly labeled as such.

```css
.sd-fork-join {
  display: grid;
  gap: 0;
  justify-items: center;
  max-width: 48rem;
  margin-inline: auto;
}
.sd-fork-join > .sd-node {
  width: min(100%, 24rem);
}
.sd-parallel-lanes {
  display: grid;
  width: 100%;
  gap: var(--s3);
  grid-template-columns: minmax(0, 1fr);
}
.sd-parallel-lane {
  display: grid;
  gap: var(--s2);
  border: 1px dashed var(--border);
  border-radius: var(--r2);
  padding: var(--s3);
  min-width: 0;
  align-content: start;
}
.sd-parallel-lane h3 {
  font-size: 0.9375rem;
  color: var(--muted);
}
@media (min-width: 40rem) {
  .sd-parallel-lanes {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}
```

```html
<figure class="sd-surface">
  <div class="sd-fork-join">
    <div class="sd-node"><strong>Start review</strong></div>
    <div class="sd-connector"><span>Start both paths</span><span aria-hidden="true">↓</span></div>
    <div class="sd-parallel-lanes">
      <div class="sd-parallel-lane">
        <h3>Path A · quality</h3>
        <div class="sd-node">Run checks</div>
        <div class="sd-down" aria-hidden="true">↓</div>
        <div class="sd-node">Collect results</div>
      </div>
      <div class="sd-parallel-lane">
        <h3>Path B · documentation</h3>
        <div class="sd-node">Review changes</div>
        <div class="sd-down" aria-hidden="true">↓</div>
        <div class="sd-node">Prepare notes</div>
      </div>
    </div>
    <div class="sd-connector">
      <span>Wait for both paths</span><span aria-hidden="true">↓</span>
    </div>
    <div class="sd-node sd-node--focus"><strong>Combine review findings</strong></div>
  </div>
  <figcaption>Illustrative parallel process with a synchronization point.</figcaption>
</figure>
```

## Stepper and status timeline

A stepper shows progress through a known ordered sequence; a timeline shows what happened when. Do
not substitute a progress indicator for chronological evidence. Distinguish done, current, planned
and blocked using visible words as well as color. Display even gaps only as an ordinal sequence, not
an elapsed-time scale.

```css
.sd-stepper {
  display: grid;
  list-style: none;
  grid-template-columns: minmax(0, 1fr);
  gap: 0;
  padding: 0;
  margin: 0;
}
.sd-stepper li {
  display: grid;
  grid-template-columns: 2rem minmax(0, 1fr);
  gap: var(--s3);
  align-items: start;
  position: relative;
  max-width: none;
  margin: 0;
  padding-bottom: var(--s3);
}
.sd-stepper li:not(:last-child)::after {
  content: "";
  position: absolute;
  left: calc(1rem - 1px);
  width: 2px;
  top: 2rem;
  bottom: 0;
  background: var(--border);
}
.sd-step-dot {
  width: 2rem;
  height: 2rem;
  border-radius: 50%;
  display: grid;
  place-items: center;
  font-weight: 700;
  color: var(--muted);
  border: 1px solid var(--border);
  background: var(--surface);
}
.sd-stepper .sd-step-body {
  min-width: 0;
}
.sd-stepper [data-state="done"] .sd-step-dot {
  color: var(--ok);
  background: var(--ok-soft);
  border-color: var(--ok);
}
.sd-stepper [data-state="current"] .sd-step-dot {
  background: var(--accent);
  border-color: var(--accent);
  color: white;
}
.sd-stepper [data-state="blocked"] .sd-step-dot {
  background: var(--risk-soft);
  color: var(--risk);
  border-color: var(--risk);
}
.sd-timeline > li[data-state="done"]:not([data-status])::before {
  background: var(--ok-mark);
}
.sd-timeline > li[data-state="pending"]:not([data-status])::before {
  background: var(--warn-mark);
}
.sd-timeline > li[data-state="blocked"]:not([data-status])::before {
  background: var(--risk-mark);
}
.sd-timeline > li[data-state="planned"]::before {
  background: var(--surface);
  border: 2px solid var(--muted);
}
@media (min-width: 48rem) {
  .sd-stepper {
    grid-auto-flow: column;
    grid-auto-columns: minmax(0, 1fr);
    grid-template-columns: none;
    gap: var(--s3);
  }
  .sd-stepper li {
    grid-template-columns: minmax(0, 1fr);
    justify-items: start;
    gap: var(--s2);
    padding-bottom: 0;
  }
  .sd-stepper li:not(:last-child)::after {
    top: calc(1rem - 1px);
    left: 2.5rem;
    right: 0;
    bottom: auto;
    height: 2px;
    width: auto;
  }
}
```

```html
<ol class="sd-stepper">
  <li data-state="done">
    <span class="sd-step-dot" aria-hidden="true">✓</span>
    <div class="sd-step-body">
      <strong>Plan</strong>
      <p class="sd-small">Complete</p>
    </div>
  </li>
  <li data-state="current" aria-current="step">
    <span class="sd-step-dot" aria-hidden="true">2</span>
    <div class="sd-step-body">
      <strong>Implement</strong>
      <p class="sd-small">In progress</p>
    </div>
  </li>
  <li>
    <span class="sd-step-dot" aria-hidden="true">3</span>
    <div class="sd-step-body">
      <strong>Validate</strong>
      <p class="sd-small">Planned</p>
    </div>
  </li>
</ol>
```

```html
<figure>
  <ol class="sd-timeline">
    <li data-state="done">
      <time datetime="2026-01-01">1 Jan</time><strong>Baseline confirmed</strong>
      <p class="sd-small">Completed.</p>
    </li>
    <li data-state="pending">
      <time datetime="2026-01-08">8 Jan</time><strong>Fix prepared</strong>
      <p class="sd-small">Deployment not verified.</p>
    </li>
    <li data-state="planned">
      <time datetime="2026-01-20">20 Jan · planned</time><strong>Review outcome</strong>
      <p class="sd-small">Pending measurement.</p>
    </li>
  </ol>
  <figcaption>
    Illustrative status timeline; spacing encodes order rather than elapsed time.
  </figcaption>
</figure>
```

## Two-lane sequence

For interaction between actors, align events in shared steps rather than drawing independent
timelines that obscure their relationship. Desktop has lanes for the actors; mobile groups the same
information by step in source order. If exact timing is relevant, label dates or times and avoid
implying equal intervals. The component is a structured sequence, not a time-scaled chart.

```css
.sd-swimlane {
  display: grid;
  gap: var(--s2);
}
.sd-swimlane-step {
  display: grid;
  grid-template-columns: minmax(0, 1fr);
  gap: var(--s2);
  border-bottom: 1px solid var(--border);
  padding-block: var(--s2);
}
.sd-swimlane-step > * {
  min-width: 0;
}
.sd-swimlane-step > h3 {
  font-size: 0.9375rem;
  color: var(--muted);
}
.sd-lane-event {
  padding: var(--s3);
  background: var(--surface-muted);
  border-radius: var(--r1);
}
.sd-lane-event[data-active="true"] {
  border-inline-start: 3px solid var(--accent);
  background: var(--accent-soft);
}
.sd-lane-event strong {
  display: block;
}
@media (min-width: 48rem) {
  .sd-swimlane-step {
    grid-template-columns: minmax(5rem, 0.55fr) repeat(2, minmax(0, 1fr));
    align-items: start;
  }
}
```

```html
<figure class="sd-surface">
  <div class="sd-swimlane">
    <div class="sd-swimlane-step">
      <h3>1 · Request</h3>
      <div class="sd-lane-event" data-active="true">
        <span class="sd-small">Client</span><strong>Sends data to service</strong>
      </div>
      <div class="sd-lane-event">
        <span class="sd-small">Service</span><strong>Receives request</strong>
      </div>
    </div>
    <div class="sd-swimlane-step">
      <h3>2 · Process</h3>
      <div class="sd-lane-event">
        <span class="sd-small">Client</span><strong>Waits for response</strong>
      </div>
      <div class="sd-lane-event" data-active="true">
        <span class="sd-small">Service</span><strong>Validates and processes</strong>
      </div>
    </div>
    <div class="sd-swimlane-step">
      <h3>3 · Response</h3>
      <div class="sd-lane-event">
        <span class="sd-small">Client</span><strong>Receives result</strong>
      </div>
      <div class="sd-lane-event" data-active="true">
        <span class="sd-small">Service</span><strong>Returns result to client</strong>
      </div>
    </div>
  </div>
  <figcaption>
    Illustrative request–response interaction; step order is not a duration scale.
  </figcaption>
</figure>
```

## Annotated explanation and cutaway

For conceptual or nontechnical explanations, a drawing can carry the actual mechanism. Show
meaningful shapes and relationships, not a sequence of labeled generic boxes. Put short annotation
numbers on the figure and matching explanation labels alongside it; use this only when the
annotations refer to real parts. Keep SVG text readable and put long explanations outside.

The example is an original, simplified schematic of a filter separating larger particles from
smaller ones; it is not a measured claim about any particular physical filter. Adapt the shapes to
the actual phenomenon, or draw a different arrangement.

```css
.sd-annotated {
  display: grid;
  gap: var(--s3);
  grid-template-columns: minmax(0, 1fr);
  align-items: center;
}
.sd-annotated > * {
  min-width: 0;
}
.sd-annotated svg {
  display: block;
  width: 100%;
  max-width: 24rem;
  margin-inline: auto;
}
.sd-annotations {
  list-style: none;
  display: grid;
  gap: var(--s3);
  padding: 0;
  margin: 0;
}
.sd-annotations li {
  display: grid;
  grid-template-columns: 1.5rem minmax(0, 1fr);
  gap: var(--s2);
  align-items: start;
  margin: 0;
}
.sd-annotation-number {
  background: var(--accent-soft);
  color: var(--accent);
  border-radius: 50%;
  width: 1.5rem;
  height: 1.5rem;
  display: grid;
  place-items: center;
  font-size: 0.875rem;
  font-weight: 700;
}
@media (min-width: 40rem) {
  .sd-annotated {
    grid-template-columns: minmax(0, 1.25fr) minmax(0, 1fr);
  }
}
```

```html
<figure class="sd-surface">
  <div class="sd-annotated">
    <svg
      viewBox="0 0 240 185"
      role="img"
      aria-label="Large particles are retained by a barrier with small openings; smaller particles can pass downward"
    >
      <title>Illustrative size-selective filter</title>
      <rect
        x="14"
        y="14"
        width="212"
        height="146"
        rx="8"
        fill="var(--surface-muted)"
        stroke="var(--border)"
      />
      <g fill="var(--accent)">
        <circle cx="70" cy="48" r="11" />
        <circle cx="148" cy="64" r="13" />
        <circle cx="112" cy="43" r="4" />
        <circle cx="202" cy="38" r="4" />
        <circle cx="101" cy="127" r="4" />
        <circle cx="202" cy="138" r="4" />
      </g>
      <g fill="var(--muted)">
        <rect x="15" y="94" width="38" height="10" rx="2" />
        <rect x="63" y="94" width="38" height="10" rx="2" />
        <rect x="111" y="94" width="38" height="10" rx="2" />
        <rect x="159" y="94" width="38" height="10" rx="2" />
        <rect x="207" y="94" width="18" height="10" rx="2" />
      </g>
      <path
        d="M202 50V85M198 80L202 85L206 80M106 110V120M102 116L106 120L110 116"
        stroke="var(--accent)"
        stroke-width="2"
        fill="none"
        stroke-linejoin="round"
      />
      <g fill="var(--surface)" stroke="var(--accent)" stroke-width="1.5">
        <circle cx="35" cy="37" r="10" />
        <circle cx="33" cy="99" r="10" />
        <circle cx="35" cy="139" r="10" />
      </g>
      <g
        fill="var(--accent)"
        text-anchor="middle"
        font-size="13"
        font-weight="700"
        font-family="var(--body)"
      >
        <text x="35" y="42">1</text>
        <text x="33" y="104">2</text>
        <text x="35" y="144">3</text>
      </g>
    </svg>
    <ol class="sd-annotations">
      <li>
        <span class="sd-annotation-number">1</span>
        <div>
          <strong>Mixed particles</strong>
          <p class="sd-small">Different particle sizes enter the filter.</p>
        </div>
      </li>
      <li>
        <span class="sd-annotation-number">2</span>
        <div>
          <strong>Barrier</strong>
          <p class="sd-small">Openings retain particles that cannot fit through.</p>
        </div>
      </li>
      <li>
        <span class="sd-annotation-number">3</span>
        <div>
          <strong>Filtered output</strong>
          <p class="sd-small">Smaller particles can pass.</p>
        </div>
      </li>
    </ol>
  </div>
  <figcaption>
    Schematic overview of size-selective filtration; other filtration mechanisms may differ.
  </figcaption>
</figure>
```
