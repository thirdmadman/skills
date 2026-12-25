# Information architecture

## Three layers, one page

- **Answer:** the strongest grounded conclusion, key comparison, or mechanism in the opening
  viewport. Prefer a specific user-facing headline rather than "Report", a giant cover, or a
  duplicate subtitle. If there is no supported single conclusion, surface the central question and
  alternatives rather than fabricate a winner.
- **Understanding:** lead with the strongest visual evidence. Complement it with other views that
  answer different questions about the same subject, such as magnitude, cause, sequence or action.
  Put the claim and qualifications next to the evidence.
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

## Compose around relationships

Identify what the reader should be able to compare, trace, decide or understand. Choose a visual
representation for that relationship before choosing surrounding cards and prose.

- Complementary views may share underlying facts: a chart makes magnitudes comparable, a status
  board communicates current decisions, and a finding card explains an important cause. Keep each
  useful view; avoid repeating full explanations or action lists.
- A concise action recap may help if it consolidates priorities. Do not attach prominent counts to
  unrelated categories to fill a metric grid.
- Keep sources findable with short labels and links. Fold lengthy source inventories or excerpts
  while preserving visible attribution for material claims.

## Component-level reading order

Inside an information card, lead with its actual finding or result. Show relevant value, short
status, key attributes, visual comparison or next action as distinct elements rather than embedding
them in a long paragraph. A fact row, indicator, diagram, or status label should communicate
something the reader needs; it is not a styling requirement. Put implementation details, long
identifiers, diagnostic commands and supporting rationale in a nearby disclosure when they do not
change the visible decision. A compact finding can show a status, a cause and a next action while
retaining the full evidence on demand. Use a short paragraph when the subject genuinely needs nuance
rather than turning prose into decorative fragments.

## Visual salience and compact composition

Choose the dominant visual according to the user's actual question, then build the page around it.
At the opening, aim for a short topic title, one concise result, and the main figure or core
comparison; the precise order may vary with the subject. Use a chart for meaningful quantitative
comparisons even when exact values also appear in a table or card. Keep the table visible when it
supports a different task; otherwise disclose it. A TOC is optional and belongs after the opening
evidence unless it is genuinely needed first. Warnings that change the decision must stay visible; a
routine caveat should be a concise, quiet note next to the relevant claim, not a large hero-sized
accent panel.

Use visible type contrast for scanning: normal-weight prose; short bold key values; blue semantic
labels; muted metadata; inline code for identifiers; occasional subtle highlight. Body text remains
normal weight even if it is accidentally placed in a definition list. Do not bold complete
paragraphs. Do not impose a fixed word quota or omit important context; instead make the overview
independently useful and fold deeper rationale, verbose evidence, alternate interpretations and
implementation details. Avoid duplicating full explanations across components; keep complementary
visuals and useful short repeated labels.
