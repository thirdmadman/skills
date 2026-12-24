# Four optional page compositions

Each composition starts with a grounded answer. Treat these as recipes, not fixed required section
orders. Reorder, omit, merge or add elements when the material calls for it. Avoid a generic hero
plus identical cards. Use the base shell and component CSS from the relevant references. Prefer the
smallest composition that answers the user's whole question.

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

- Verdict or central finding; contextual metrics only when facts warrant them.
- Strongest evidence in an appropriate chart, comparison or mechanism diagram.
- Relevant additional findings with status, limits, and sources.
- Details: supporting tables, code, data and assumptions.
- Next steps/recommendations only if appropriate.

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
