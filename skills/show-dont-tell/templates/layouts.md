# Optional page compositions

Each composition starts with a grounded answer. In a visual explanation, prioritize the main figure
over dense tables, long introductory context and the TOC. The title identifies the subject; put a
short conclusion and actual visual in the first useful screen. Identify the relationships to
visualize first, then choose or combine the layouts below. Use a combination that fits the actual
relationships; the component library is not a checklist. Treat these as recipes, not fixed required
section orders. Reorder, omit, merge or add elements when the material calls for it. Avoid a generic
hero plus identical cards. Use the base shell and component CSS from the relevant references. Prefer
the smallest composition that answers the user's whole question.

## 1. Concept explainer

Use for "How does X work?" across technical and nontechnical topics.

- Headline answering the question; one sentence of context.
- The key mechanism as a process, annotated figure, analogy or hierarchy; caption the actual
  insight.
- Two or three supporting steps or examples if needed.
- Important limits/edge cases; details for full explanation or definitions; sources.

```html
<header>
  <h1>How the mechanism works</h1>
  <p>State the core insight.</p>
</header>
<section id="mechanism">
  <h2>The mechanism</h2>
  <!-- Flow or annotated figure -->
</section>
<section id="limits">
  <h2>Where it differs</h2>
  <!-- Essential limitations and optional disclosure -->
</section>
```

## 2. Decision / comparison

Use for choices and competing approaches.

- State the recommendation if supported, or what decision hinges on.
- Side-by-side view of relevant differences; aligned values and conditions.
- Trade-offs and meaningful uncertainty, not invented rankings.
- Decision rationale, alternate scenarios and deeper evidence in disclosures.
- Sources.

```html
<header>
  <h1>The trade-off that matters</h1>
  <p>State the conclusion and its condition.</p>
</header>
<section id="options">
  <h2>Compare options</h2>
  <!-- Aligned panels, bars or comparison table -->
</section>
<section id="tradeoffs">
  <h2>Trade-offs and constraints</h2>
  <!-- Visible caveats; optional detail -->
</section>
```

## 3. Process / roadmap

Use for a workflow, troubleshooting, cause-and-effect, or plan.

- Opening result or destination and current state.
- Ordered stages or architecture of dependencies; highlight what changed and why.
- Branches, blockers, responsibilities, or decision points when known.
- Expandable per-stage details, logs or rationale; sources.

```html
<header>
  <h1>The path from problem to outcome</h1>
  <p>State the goal and status.</p>
</header>
<section id="steps">
  <h2>Sequence</h2>
  <!-- Responsive flow or timeline -->
</section>
<section id="risks">
  <h2>Blockers and decisions</h2>
  <!-- Material issues remain visible -->
</section>
```

## 4. Analytical overview

Use for an audit, investigation, research or metric report.

- Compact verdict followed immediately by the strongest evidence; put secondary metrics alongside or
  after the figure rather than making them a mandatory first screen.
- Pair a meaningful quantitative comparison with status or explanation when both help the reader. A
  chart, compact board and selected findings can complement one another. Put lengthy per-item
  evidence behind contextual disclosure; avoid repeating entire explanations.
- A mechanism or timeline can show the cause or change that the main comparison cannot convey.
- Keep supporting tables, code, data, assumptions and sources available. Consolidate next actions
  where doing so improves usability.

```html
<header>
  <h1>What the evidence shows</h1>
  <p>State the main finding and scope.</p>
</header>
<section id="evidence">
  <h2>Primary evidence</h2>
  <!-- Chart or comparison with source and units -->
</section>
<section id="findings">
  <h2>Other material findings</h2>
  <!-- Findings, caveats and optional detail -->
</section>
```

All snippet comments are instructions to the author, not final output. Use real headings and
content. If a long output has several major sections, add the compact anchor TOC pattern from
components.md; the source section is omitted only when nothing material depends on external or
inspected sources.

## 5. Compact dashboard / mixed evidence

Useful when several related findings have different shapes: a headline result, a chart, a few
measurable indicators, a state summary and optional evidence. This is not limited to software; it
can explain an investigation, course progress, comparison, or research question. Place only metrics
with real meaning at the top. Let a chart or diagram take the larger region, with a compact
supporting block alongside it. Keep the long supporting material in disclosures, not a chain of
full-width text panels.

Use the shared .sd-metrics and .sd-split classes from base.md and select appropriate component
patterns. The following shows a layout contract, not fixed sections or content to reproduce.

```html
<header>
  <h1>What matters right now</h1>
  <p>One grounded conclusion with its most important condition.</p>
</header>
<section class="sd-split">
  <div>
    <h2>Primary evidence</h2>
    <!-- An appropriate full-width comparison, figure or chart. -->
  </div>
  <div class="sd-stack">
    <!-- Distinct secondary evidence or compact metrics; omit if unnecessary. -->
  </div>
</section>
<section>
  <h2>Findings and actions</h2>
  <!-- Compact complementary status, explanation or action view; use one or combine as useful. -->
</section>
<details class="sd-disclosure">
  <summary>Supporting evidence and context</summary>
  <div class="sd-disclosure__body">
    <!-- Actual optional supporting material. -->
  </div>
</details>
```

## 6. Bento-style hierarchy

Use unequal cell spans to communicate importance, not for filling decorative holes. A large
mechanism or comparison can occupy two of three columns on desktop. A smaller cell can hold a
glossary entry, a metric or a specific implication. A full-width row suits wide figures or tables.
The base grid defaults to a single column and keeps DOM order on a small device; do not set fixed
row heights or force a masonry arrangement when it disrupts reading order.

The first cell should be the primary information, not a sidebar that appears first on mobile. Use
only as many cells as needed. The example classes are implemented in base.md.

```html
<section class="sd-bento">
  <article class="sd-surface sd-span-2">
    <h2>Primary mechanism</h2>
    <!-- Main figure: mechanism, comparison or evidence. -->
  </article>
  <div class="sd-stack">
    <!-- One or more compact supporting components, not filler cards. -->
  </div>
  <article class="sd-surface">
    <h3>Key implication</h3>
    <!-- Relevant short explanation or KPI. -->
  </article>
  <article class="sd-surface sd-span-2">
    <h3>Supporting relationship</h3>
    <!-- A second visual only if it adds new information. -->
  </article>
  <div class="sd-span-all">
    <!-- Optional wide table, sequence or detail block. -->
  </div>
</section>
```

## 7. Figure + explanation (asymmetric)

Use a wide central diagram and a narrow label/evidence column for a concept, illustrated mechanism,
comparison, or annotated figure. Let the actual subject drive the drawing. The secondary column
contains a small number of directly relevant points, not a long essay. The split layout stacks
figure first on narrow screens. Place essential warnings in normal reading order, and keep callout
identifiers adjacent to the details they describe.

```html
<section>
  <h2>The relationship that explains the result</h2>
  <div class="sd-split">
    <figure class="sd-surface">
      <!-- Inline SVG or flexible HTML showing the actual relationship. -->
      <figcaption>Short interpretation of this figure.</figcaption>
    </figure>
    <aside class="sd-stack">
      <!-- Matching annotation list, key facts or caveats. -->
    </aside>
  </div>
  <details class="sd-disclosure">
    <summary>Deeper explanation</summary>
    <div class="sd-disclosure__body">
      <!-- Full reasoning if it is needed. -->
    </div>
  </details>
</section>
```

## 8. Dense finding index + expandable details

For many independent issues, observations, alternatives or examples, a concise index can follow a
meaningful primary visualization or act as the overview when no visual relationship is useful:
status, short finding, and relevant next step or evidence. Follow it with only the findings that
need more explanation. Avoid repeating a full visible paragraph in both a summary table and its
detail card. A disclosure can be inside a finding when the reader will benefit from inspecting its
full evidence. On mobile, independent finding cards stack; wide genuinely tabular data may scroll
locally.

```html
<section>
  <h2>Findings at a glance</h2>
  <!-- Compact state summary, aligned table, or brief labeled index. -->
</section>
<section class="sd-findings">
  <!-- Independent finding cards with their own mini composition:
       decision or status, relevant facts, one visual or action, optional disclosure. -->
</section>
```

## Selecting the visual rhythm

| Situation                    | Useful combination                                                            |
| ---------------------------- | ----------------------------------------------------------------------------- |
| Dense operational overview   | KPI strip + ranked bars + state summary + folded evidence                     |
| Competing choices            | Aligned feature cards or table + trade-off pairs + conditional recommendation |
| Conceptual explanation       | Annotated figure + short misconception correction + optional depth            |
| Incident, event or story     | Status timeline + causal or feedback diagram + findings                       |
| Multi-stage plan             | Stepper + parallel paths or decision branches + action list                   |
| Structured research findings | Claim/evidence blocks + appropriately scaled chart + caveats                  |
| Simple single relationship   | One primary figure or comparison, no forced card grid                         |

These are combinations, not mandatory templates. Mix full-width figures, compact groups, unframed
sections and optional cards as appropriate. Never make every section the same grid of same-sized
boxes. When a suitable block is absent, adapt one or create an original representation with the base
palette and mobile behavior.
