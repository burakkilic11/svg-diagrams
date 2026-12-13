---
name: svg-diagrams
description: Draw compact, inline SVG diagrams for technical explanations when the user asks for an SVG, box-and-arrow diagram, or kutulu şema of a system, architecture, or process. Use for rendered diagrams in the conversation or standalone SVG source when requested.
---

# SVG diagrams

Draw the explanation as an SVG with shapes, labels, and connectors. Keep the visual itself as the primary deliverable. Use the user's language for visible text.

## Compose the diagram

- Start with the main path. Use arrows for sequence or dependencies and labeled containers for membership. Give side-by-side operations a shared label that explains their relationship. Mark concurrency only when established and label alternative branches with their conditions. Reserve a clear lane for a return arrow and put its condition next to the line. Show the first pass and the repeated step distinctly when the difference matters to the explanation.
- Separate configuration, startup selections, and runtime observations. Label a configured cap as a maximum, with units where relevant. If startup logs supply the evidence, identify the diagram as the configured flow when readers could mistake it for a request trace. Keep backend names tied to the operations or phases the source confirms. For example, `max_workers=4` becomes `Up to 4 workers`, and a backend logged for prefill is labeled for that phase. Mark proposed optimizations as experiments.
- Aim for compact rounded boxes, a subtle theme-aware surface when useful, slightly tinted fills, and restrained outlines. Give colors stable meanings that are also apparent from the labels. Use short node labels and keep secondary text to the details needed to follow the path. Give a distinct question, such as an experiment plan, its own compact SVG.

## Build and show it

- Use SVG `rect`, `text`, `line`, `path`, `g`, and `marker` elements for the diagram, including its text. Avoid scripts, event handlers, external resources, and `foreignObject` in the SVG. Add an accessible name and a short description of any relationship the labels alone cannot convey. Give marker and label IDs a unique prefix when multiple drawings share a page.
- Design for the actual width of the chat surface, including about 320 CSS px. Use percentage positions and stable text sizes for simple layouts. Aim for at least 8 px of horizontal breathing room inside each node and keep supporting text at least 11 px on screen. Shorten or split labels at phrase boundaries, widen boxes, or reflow. Check arrowheads, captions, and loop labels for clearance as well as text clipping.
- For an inline Codex response, use the available Visualize skill's HTML fragment and conversation rendering contract. Place the SVG in the fragment and use the conversation reference in the final answer. The optional [flow starter](flow.html) demonstrates shape treatment, theme colors, connectors, and mobile scale. Adapt its labels and geometry to the request.
- If the user asks for an SVG file or its source, provide self-contained SVG with an SVG namespace, explicit dimensions or a suitable `viewBox`, and styles resolved without Codex theme variables. When inline rendering is unavailable, use any available image preview for the SVG or provide the file link. A data URI or host-specific metadata is unnecessary for the drawing.

## Verify and deliver

- Trace the main path and each branch against the source. Check that loop conditions, configuration limits, and backend scopes remain clear when reading the diagram alone.
- For a new inline layout with tight labels or branches, preview at normal and narrow content widths. Prefer local checks that return measurements of rendered text bounds and box insets. If image inspection is needed, combine widths in one preview when practical. Deliver only the finished diagram unless the user asks to see the checks.
