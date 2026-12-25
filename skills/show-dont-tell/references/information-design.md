# Information architecture

## Three layers, one page

- **Answer:** the strongest grounded conclusion, key comparison, or mechanism in the opening
  viewport. Prefer a specific user-facing headline rather than "Report", a giant cover, or a
  duplicate subtitle. If there is no supported single conclusion, surface the central question and
  alternatives rather than fabricate a winner.
- **Understanding:** use one primary diagram or comparison directly supporting the takeaway. Add
  subsequent figures only as they establish a new fact or illuminate a different part. Put the claim
  and qualifications next to the evidence; a reader should not hunt for the explanation.
- **Detail on demand:** put long proof, optional derivations, logs, full file lists, citations with
  extensive descriptions, and exhaustive supporting tables in contextually labeled disclosures. The
  source list itself should stay findable and generally visible; long source excerpts can unfold.

This combines inverted-pyramid ordering with progressive disclosure. Avoid making the user click to
discover basic meaning. Two disclosure nesting levels maximum; use adjacent independent disclosures
rather than deeply nesting. Allow more than one open when comparisons matter. Name each disclosure
specifically, e.g. "Why the retry multiplies requests" instead of "Read more". A closed disclosure
should have enough visible context to explain its purpose.

## Evidence and context

- Derive content from the user's question, the relevant conversation and authorized sources. Retain
  the latest decisions and report contradictions, material missing facts, and changed assumptions
  when they affect the answer.
- Distinguish observed fact, hypothesis, illustrative example and recommendation with words (not
  only color). Use an explicit "not measured" or "unknown", never a fictional zero. Preserve ranges,
  units, numerator/denominator, date, scope and caveats. Avoid claiming causation from mere
  correlation.
- Put source markers next to claims and link to a final Sources section or the corresponding local
  file reference. Show the title/path and relevant line, date, or section when known. Do not create
  fictional evidence or make unverified links look verified. Optional long raw evidence may be
  folded, but material evidence remains visible.
- If using excerpts of code/logs, preserve significant indentation and characters as escaped text.
  Prefer an informative excerpt plus a disclosed longer excerpt instead of entire files.
- Avoid arbitrary counts, invented severity scores, decorative badges or placeholders in the final
  document. A metric card needs a measured value and context. A bar needs a meaningful comparable
  quantity.
- No duplicate summary in chat. Use the page to carry the full answer.

## Microcopy and editorial density

Use headings that communicate meaning, short paragraphs, direct labels, consistent units and
readable sentences. Replace a redundant paragraph with a figure only if the figure clarifies it. Use
bullets for discrete points and a prose paragraph for nuance. Never force all content into
equal-sized cards. Show conclusions before explanations, not before necessary cautions.

Use the reader's vocabulary. A disclosure label should predict what opens. Controls should say what
they change. Keep interaction optional for understanding unless the user explicitly requests an
interactive model. A long page benefits from a short anchor TOC, not a permanently large mobile
header.

## Choose, then compose

Assign ownership before writing: a heading owns the answer; a chart owns measured differences; a
board or finding card owns the finding's disposition and action; a mechanism diagram owns causal
relationships; a timeline owns meaningful changes over time. Use only the owners the question needs.
A short label or cross-link is useful repetition; repeating the rationale or action is not.

- If a chart plus a board answers a status question, put longer diagnoses in disclosures on the
  corresponding rows or in linked details. If cards already convey status and action, skip the
  separate board or reduce it to a one-line-per-item index. Neither pattern is mandatory.
- A recap should supply a new decision or consolidated action order, not repeat earlier action
  lists. Do not attach prominent counts to unrelated categories just to fill a metric or summary
  grid.
- Keep the source list findable with short source labels and links. Fold lengthy source inventories
  or excerpts, while keeping enough visible attribution to locate material claims.

## Component-level reading order

Inside an information card, lead with its actual finding or result. Show relevant value, short
status, key attributes, visual comparison or next action as distinct elements rather than embedding
them in a long paragraph. A fact row, indicator, diagram, or status label should communicate
something the reader needs; it is not a styling requirement. Long supporting text can stay in a
nearby disclosure. Do not repeat the same conclusion word-for-word across a headline, card, chart
caption and summary. Use a short paragraph when the subject genuinely needs nuance rather than
turning prose into decorative fragments.

## Visual salience and compact composition

Choose the dominant visual according to the user's actual question, then build the page around it.
At the opening, aim for a short topic title, one concise result, and the main figure or core
comparison; the precise order may vary with the subject. If a table merely repeats an early ranking
or status overview, move it after the visual or into supporting detail. A TOC is optional and
belongs after the opening evidence unless it is genuinely needed first. Warnings that change the
decision must stay visible; a routine caveat should be a concise, quiet note next to the relevant
claim, not a large hero-sized accent panel.

Use visible type contrast for scanning: normal-weight prose; short bold key values; blue semantic
labels; muted metadata; inline code for identifiers; occasional subtle highlight. Body text remains
normal weight even if it is accidentally placed in a definition list. Do not bold complete
paragraphs. Do not impose a fixed word quota or omit important context; instead make the overview
independently useful and fold deeper rationale, verbose evidence, alternate interpretations and
implementation details. Avoid duplicating a failure description, action, and caveat across the
table, card, figure caption and bottom line.
