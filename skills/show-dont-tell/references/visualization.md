# Choose the representation

Start with the relationship to communicate, before selecting a component. A visual is useful when it
makes magnitude, direction, structure, sequence or a difference easier to perceive than a list of
facts. Use comparable marks for comparable data; a group of cards with numbers does not communicate
magnitude as clearly as a shared-scale chart. Complement a main figure with explanations and other
visual perspectives when helpful, even when they share underlying facts. One figure should have one
principal purpose; label the actual finding, relationship or mechanism.

| Question                                       | Prefer                                                                   | Avoid                                                      |
| ---------------------------------------------- | ------------------------------------------------------------------------ | ---------------------------------------------------------- |
| Which is larger, by how much?                  | Horizontal bars, sorted where meaningful; use common base/scale          | Decorative circles with unrelated areas, arbitrary scores  |
| How did it change over time?                   | Line with readable axes/time and stated units; bars for discrete periods | Connecting unrelated categories, smoothing invented points |
| What shares form a whole?                      | Stacked 100% bar with labels, waffle for simple proportions              | Pie for too many categories or unknown denominator         |
| How do alternatives differ?                    | Aligned side-by-side comparison, table or small multiples                | Unaligned scales, separate card essays                     |
| How does a process work?                       | Ordered steps, flow with named connections, branches when meaningful     | Unlabeled arrows, giant landscape SVG on mobile            |
| How do systems depend on one another?          | Layered/grouped architecture, hierarchy, labeled edges                   | Box soup, misleading containment/causality                 |
| What happened when?                            | Timeline in temporal order, distinguish planned from actual              | Equal spacing implying proportional time without a note    |
| Where are risks or relationships concentrated? | Matrix with discrete labels and legend; table if exact values matter     | Arbitrary colors without scale, fake quantitative heatmap  |
| What is the conceptual mechanism?              | Concrete visual analogy or annotated close-up, with explanation/limits   | A glossary disguised as a diagram                          |
| What evidence supports a finding?              | Claim with observed evidence, bounded data table or snippet and citation | Unsupported metrics or fabricated sources                  |

## Choose a component variation

Prefer a ready-made pattern when it expresses the relationship with less reading. The following are
optional choices, not a list of components every document needs. Select the case-specific
arrangement before writing the surrounding prose.

| Need                                   | Pattern                                                         |
| -------------------------------------- | --------------------------------------------------------------- |
| Headline metric with measured change   | KPI with delta + sparkline; show period and values              |
| Known completion or utilization        | Linear progress or radial fraction with denominator             |
| Matched before/after                   | Compact pair with the actual delta and common conditions        |
| Compare with an explicit target        | Bullet chart with actual value and target marker                |
| Show a bounded part-to-whole           | Stacked bar or donut with directly labeled values               |
| Discrete periods / short categories    | Columns on a shared zero-based scale                            |
| Interval, uncertainty or position      | Dot/range plot with a defined scale and meaningful bounds       |
| Positive and negative changes          | Diverging bars with a common zero and symmetric scale           |
| Finding with multiple attributes       | Status finding card, fact rows, focused action, optional detail |
| Separate observation from inference    | Evidence strip with observed / hypothesis / check               |
| Guidance or alternatives               | Do/Don't, criterion-aligned choices, or explicit trade-off pair |
| Decision with mutually exclusive paths | Labeled branching flow                                          |
| Iterative mechanism                    | Cycle or feedback loop with the return condition shown          |
| Concurrent or interacting actors       | Parallel lanes, fork/join, or step-grouped two-lane sequence    |
| Current stage or milestone status      | Stepper or status timeline                                      |
| Mechanism with identifiable parts      | Annotated schematic, cutaway, or concrete visual analogy        |

The markup for these patterns is in the existing templates. Reuse their internal composition, not
just the outer card class. Use different representations for different questions, preserve the light
design tokens, and omit filler elements. If the template is unsuitable, draw the appropriate
representation yourself.

## Numerical honesty

Use consistent units and scales. Bars normally start from zero; for signed data show a shared zero
line and meaningful direction. Lines can use a non-zero scale if labeled clearly. Do not imply
measured continuity across missing samples; leave a gap. State dates, denominator, sample size and
missing data when material. A percentage requires a denominator or explicit scope; percentages
forming a whole should total 100% within explained rounding. For incompatible metrics use separate
plots, not a common scale. Avoid a dual axis unless indispensable and clearly explained.

Show exact amounts near marks when helpful; labels and legends must remain legible at phone size. Do
not convert words like "high risk" to numbers without a real rubric. Where only ordinal labels
exist, use categories with text. Use color consistently and with a textual cue.

## Diagram and interaction judgment

Use HTML/CSS for flexible labeled nodes, steps and comparisons. Use SVG for shapes and connectors
that need spatial relationships. If an SVG gets too dense, split it into smaller related figures or
add a distinct vertical mobile layout. Label arrows with verbs. Indicate what is a grouping versus a
dependency; show direction and state only if supported. Use concise prose for what does not benefit
from a visual. Put detailed rationale and evidence in disclosure; keep the visual relationship and
essential interpretation visible.

Nav interactions (details, tabs, filtering, selected scenario) are allowed when they reveal or
organize content. Only build calculators, real simulations or live computations on explicit request.
Illustrative animations can show existing steps or state transitions, not invent an executable
model. Never require animation to see the conclusion, and respect reduced motion. Every figure needs
a meaningful caption or nearby explanatory heading.

## Semantic encoding

A data mark can encode magnitude by length, position or area and a distinct categorical state by
color. Only add that second channel when the category is real, relevant and explicitly labeled. Do
not turn an unordered single numeric series into a rainbow. Use the base roles for status-aware
charts and diagrams, and distinguish historical severity from present status when needed. For a
single comparison without a second variable, keep the same blue mark. Use neutral dots for routine
timeline events; color only meaningful changes, warnings, actual errors, outstanding work or
verified resolutions.
