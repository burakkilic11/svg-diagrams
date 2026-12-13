# SVG Diagrams for Codex

A Codex skill for drawing compact technical diagrams with SVG. Use it to explain request flows, system components, branches, loops, and execution paths. The skill checks source claims and label spacing at narrow chat widths.

![An API request flows from an API server, through a scheduler, to GPU execution.](request-flow.svg)

## Install

In Codex, ask the built-in installer to install the [skill](SKILL.md):

> Use `$skill-installer` to install the skill at path `.` from `https://github.com/burakkilic11/svg-diagrams` and name it `svg-diagrams`.

For manual installation, copy [SKILL.md](SKILL.md), [flow.html](flow.html), [topology.html](topology.html), and [mode-switch.html](mode-switch.html) into your chosen skill directory.

| Scope | Destination |
| --- | --- |
| All projects | `~/.agents/skills/svg-diagrams` |
| One project | `.agents/skills/svg-diagrams` in that project |

Restart Codex if the skill does not appear. See the [Codex skills documentation](https://learn.chatgpt.com/docs/build-skills) for local discovery and installation.

## Use

> Use `$svg-diagrams` to show how a request moves from the API server through the scheduler to the GPU. Use only the settings and mechanisms supported by the supplied log.

> `$svg-diagrams` ile bu mimariyi telefonda da okunabilir bir şema olarak göster. Koşullu dönüş okunu etiketle.

The skill uses the Visualize feature for inline rendering when it is available in the Codex client. Ask for a standalone SVG if you want an editable file or your client has no inline preview. The skill itself requires no packages or API keys.

## Diagram patterns

- Use the [flow starter](flow.html) for an execution sequence.
- Use the [topology starter](topology.html) to show nested components and shared connections.
- Use the [mode-switch starter](mode-switch.html) to compare two paths in one diagram when the chat surface supports interaction.

For a multi-view explanation, finish and verify the overview before drawing each detail view. The skill carries the same component names and color meanings across views.

## License

[MIT](LICENSE)
