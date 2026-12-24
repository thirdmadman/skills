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
  add a visible "Scroll horizontally for more" hint when applicable. Do not use body overflow
  hiding, clipping, or a globally fixed canvas.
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

Use the base text sizes (1rem ≈ 16px body; 0.875rem secondary; no meaningful labels below 13px),
reasonable line heights, and wrapping for translated headings. Touch controls should be roughly 44
CSS px tall when practical, with spacing and descriptive labels. Never rely on hover for meaning or
actions. Use contrast and explicit status text rather than color alone. No separate WCAG
certification or extensive assistive-technology workflow is required.

Use ordinary document scrolling. A compact disclosure TOC is better on a phone than a large fixed
bar. If using a sticky header, account for its height with scroll margins. Prefer normal anchor
links; if JS uses history changes, handle unsupported file-origin history safely. Avoid intercepting
normal scroll and gestures for decorative behavior. Use motion only for an explained change, and
make final states visible under reduced motion.
