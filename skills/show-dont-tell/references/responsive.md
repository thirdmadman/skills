# Mobile-first implementation

Build a normal scrolling document with its narrowest layout first. Use the viewport meta in the base
and expand grids at content-appropriate breakpoints. Use 320 CSS px as the minimum narrow width;
support common portrait 360–430 px and wide screens. Do not shrink the entire page to fit.

## Reflow and overflow

- Use `min-width: 0` on grid/flex children, `minmax(0,1fr)`, flexible widths, `max-width: 100%`, and
  wrapping for long words, URLs, filenames and inline code. Avoid unbounded fixed widths. Use
  explicit grid breakpoints or `repeat(auto-fit,minmax(min(100%, 12rem),1fr))` when appropriate.
- Default comparison layout to a single column; widen to side by side only when both are readable.
  Preserve the comparison's category order. Prefer horizontal bars for long labels, with values
  outside the bar.
- Constrain genuinely wide data tables and preformatted snippets to a local `.sd-scroll` wrapper;
  add a visible "Scroll horizontally for more" hint when applicable. Always use a `div` wrapper for
  tables, never a `p`; HTML parsing closes paragraphs before a table and breaks containment. Do not
  use body overflow hiding, clipping, or a globally fixed canvas.
- Dense tables: keep the key comparison visible above, optionally use a compact mobile summary, then
  the full table in a bounded scroller. Do not discard columns or hide a material caveat.

## Diagrams

Set SVG viewBox and sensible intrinsic width/height. A viewBox scales but does not reflow. Do not
scale a detailed desktop drawing into unreadably small labels. Choose a CSS-based vertical flow,
small multiples, or distinct mobile layout. A local scroll/expand view is acceptable for irreducibly
wide evidence with a readable overview. Keep labels in HTML when possible; long text in SVG will not
wrap automatically. Give wide and narrow variants unique IDs, including SVG markers/gradients. Keep
the same facts and links in either variant.

## Touch, typography and motion

Use the base text sizes (15px body, 13px secondary, 12px compact short status badges only),
reasonable line heights, and wrapping for translated headings. Touch controls should be roughly 44
CSS px tall when practical, with spacing and descriptive labels. Never rely on hover for meaning or
actions. Use contrast and explicit status text rather than color alone. No separate WCAG
certification or extensive assistive-technology workflow is required.

Use ordinary document scrolling. A compact disclosure TOC is better on a phone than a large fixed
bar. If using a sticky header, account for its height with scroll margins. Prefer normal anchor
links; if JS uses history changes, handle unsupported file-origin history safely. Avoid intercepting
normal scroll and gestures for decorative behavior. Use motion only for an explained change, and
make final states visible under reduced motion.

## Compound cards and mixed-size grids

- Use the smallest readable arrangement for the content. A compact KPI can share a row with another
  short KPI if both fit, but a finding with facts and actions usually needs a full phone-width card.
  Do not force two narrow columns just because the desktop example uses two. Let metric rows fill
  their width; avoid a lone small tile next to unused columns. The base handles five metrics as
  three plus two at suitable widths; omit a low-value metric before adding more layout chrome.
- Use compact status words (Verify, Cleanup, Closed, Monitor). Let them wrap at word boundaries when
  needed; never split an ordinary word merely to fit a pill. Reserve sufficient width for the status
  column, or use the responsive board pattern instead of a dense table. A title and its status may
  move onto separate lines. Keep evidence labels and values visible; a definition list can stack
  when its terms or values become long. Long explanations belong in labeled normal-weight
  paragraphs, not fact rows.
- Use one column for bento and split layouts by default. Span cells only at a wide breakpoint. Do
  not set fixed heights, dense grid auto-placement, visual reordering or forced empty cells.
- Stack Do/Don't panels, choice cards and parallel lanes on narrow widths. Keep their labels so
  their distinction remains apparent. Pairings and sequence steps retain the same logical order.
- For mini-plots, exact values and meaningful units remain readable in HTML. A sparkline may
  compress because it encodes trend shape, but numeric labels must not shrink with it. Column charts
  with long labels should become horizontal bars or a bounded chart; do not wrap them into
  misleading rows.
- For donut/radial charts, use a small number of segments and wrap legends; show exact totals and
  values in normal text. Range, signed and benchmark plots retain both axis ends and their zero or
  target markers on mobile. Keep supporting labels outside the bars when space is limited.
- For branches, loops and swimlanes, confirm that labels still make direction or concurrency clear
  after stacking; replace desktop-only connector geometry with readable inline labels when needed.

- Reflow based on available component width, not just viewport width. Two finding cards can fit the
  desktop page while the Do/Don't panels inside each still need to stack. Use auto-fit with bounded
  minimum sizes, or container queries for charts. Align unequal guidance panels to the start; do not
  stretch the shorter panel to fill the taller one. Reset headings and list margins locally so
  browser defaults never add unexplained top or bottom space.
- Keep the first viewport useful at 320–600px. Do not place lengthy preambles, full status tables,
  secondary caveats or a navigation menu before the primary figure by default. Unless metrics are
  the primary answer, put them beside or below that figure. Move detailed context down or behind
  disclosure, without losing any material fact.
