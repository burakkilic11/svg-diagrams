---
name: svg-diagrams
description: Explain systems with inline SVG diagrams, including architecture and topology, component anatomy, execution paths, and comparisons that let readers switch between modes. Use for technical diagram, box-and-arrow, or kutulu şema requests and for standalone SVG when requested.
---

# SVG diagrams

Draw the explanation as an SVG with shapes, labels, and connectors. Keep the visual itself as the primary deliverable. Use the user's language for visible text.

## Plan the explanation

- Identify the question each diagram answers. Use the smallest set of views that covers the requested relationships. A single overview can show several levels with nested groups. Add a zoom or a separate execution view when the same diagram would be hard to read. Name the same component consistently across views.
- Identify which facts affect the drawing before researching. When research is needed, batch related lookups and use the results to confirm the connections, boundaries, and labels the diagram depends on. Follow up on gaps that would change the answer. Include exact counts, speeds, and model variants when they are requested or help explain the relationship.
- Place each diagram beside the text it explains. Define unfamiliar terms immediately before they matter. Add a short takeaway or scope note after a diagram when it helps interpret the view. Keep dense facts and source citations in the surrounding prose. Use a title inside the diagram when it needs to stand on its own.
- Match the layout to the relationship. Use nested containers for anatomy, a shared rail or layered nodes for topology, directional connectors for execution, and aligned panels for a comparison. In an overview, compress repetition with a clearly labeled count or a representative subset. For a zoom, connect the highlighted part to its detail view with a matching label or a distinct leader.

## Build one diagram at a time

- When the request needs several views, finish and check the first useful diagram before starting the next. Confirm shared facts early and handle detail-specific questions when building their view. Move on once the current diagram answers its question. Carry its component names, colors, and established relationships into the next view.
- Keep independently useful diagrams in separate fragments and present them in reading order. Keep a comparison together when it relies on one shared layout or a mode switch. For Codex inline visuals, follow the Visualize delivery contract and place the separate references in order in the final response. Honor any review checkpoint the user requests between diagrams.

## Compose the diagram

- Start with the main path. Use arrows for sequence or dependencies and labeled containers for membership. Give side-by-side operations a shared label that explains their relationship. Mark concurrency only when established and label alternative branches with their conditions. Reserve a clear lane for a return arrow and put its condition next to the line. Show the first pass and the repeated step distinctly when the difference matters to the explanation.
- Separate configuration, startup selections, and runtime observations. Label a configured cap as a maximum, with units where relevant. If startup logs supply the evidence, identify the diagram as the configured flow when readers could mistake it for a request trace. Keep backend names tied to the operations or phases the source confirms. For example, `max_workers=4` becomes `Up to 4 workers`, and a backend logged for prefill is labeled for that phase. Mark proposed optimizations as experiments.
- Aim for compact rounded boxes, a subtle theme-aware surface when useful, slightly tinted fills, and restrained outlines. Preserve the meaning of colors across related views and pair them with labels or line styles. Add a small legend when several connection types recur. Mark illustrative layouts as schematic when positions or counts could be read as physical facts.
- Compare like with like. Align shared components in comparison views and use a common scale and explicit units for quantities. Identify qualifiers that change the comparison, such as per-device versus aggregate, one-way versus bidirectional, and theoretical versus measured.

## Show changing paths

- Use an interactive mode switch when seeing a path change in place materially helps explain the system and the host supports it. Keep shared nodes fixed. Update the active connectors, optional or bypassed nodes, and one short explanation that states what changes. Use concise, keyboard-accessible controls and a live text summary. The [mode-switch starter](assets/mode-switch.html) implements this pattern with one SVG.
- Keep the SVG passive. Put any state handling in the enclosing Visualize fragment, with no external calls. Follow Visualize guidance for local state and provide a readable default. For a standalone SVG or a host without interaction, use clearly labeled static views when both paths matter.

## Build and show it

- Use SVG `rect`, `text`, `line`, `path`, `g`, and `marker` elements for the diagram, including its text. Avoid scripts, event handlers, external resources, and `foreignObject` in the SVG. Add an accessible name and a short description of any relationship the labels alone cannot convey. Give marker and label IDs a unique prefix when multiple drawings share a page.
- Design for the actual width of the chat surface, including about 320 CSS px. Use percentage positions and stable text sizes for simple layouts. Aim for at least 8 px of horizontal breathing room inside each node and keep supporting text at least 11 px on screen. Shorten or split labels at phrase boundaries, widen boxes, or reflow. Check arrowheads, captions, and loop labels for clearance as well as text clipping.
- For an inline Codex response, use the available Visualize skill's HTML fragment and conversation rendering contract. Place the SVG in the fragment and use the conversation reference next to its explanation. Adapt the [flow starter](assets/flow.html) for a linear sequence or the [topology starter](assets/topology.html) for nested groups and shared connections. Stack comparison panels on narrow screens when side-by-side text would become cramped.
- If the user asks for an SVG file or its source, provide self-contained SVG with an SVG namespace, explicit dimensions or a suitable `viewBox`, and styles resolved without Codex theme variables. When inline rendering is unavailable, use any available image preview for the SVG or provide the file link. A data URI or host-specific metadata is unnecessary for the drawing.

## Verify and deliver

- Trace the main path and each branch against the source. Check that loop conditions, configuration limits, and backend scopes remain clear when reading the diagram alone. For a mode switch, check every state, the selected control, and the updated summary.
- Check SVG validity, label fit, and connector clearance from the layout. For dense or unfamiliar layouts where those checks leave a real uncertainty, use an available preview and check normal and narrow widths together when practical. If the optional preview is unavailable, use local geometry checks and simplify the crowded area as needed.
- Treat a readable diagram with verified relationships and working requested interactions as complete. Fix defects that affect reading or correctness. Present the finished visual in the response.
