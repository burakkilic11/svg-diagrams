# SVG Diagrams for Codex

A Codex skill for drawing compact technical diagrams with SVG. Use it to explain request flows, system components, branches, loops, and execution paths. The skill checks source claims and label spacing at narrow chat widths.

![An API request flows from an API server, through a scheduler, to GPU execution.](request-flow.svg)

## Install

In Codex, ask the built-in installer to install the [skill](SKILL.md):

> Use `$skill-installer` to install the skill at path `.` from `https://github.com/burakkilic11/svg-diagrams` and name it `svg-diagrams`.

For manual installation, copy [SKILL.md](SKILL.md) and [flow.html](flow.html) together into your chosen skill directory.

| Scope | Destination |
| --- | --- |
| All projects | `~/.agents/skills/svg-diagrams` |
| One project | `.agents/skills/svg-diagrams` in that project |

Restart Codex if the skill does not appear. See the [Codex skills documentation](https://learn.chatgpt.com/docs/build-skills) for local discovery and installation.

## Use

> Use `$svg-diagrams` to show how a request moves from the API server through the scheduler to the GPU. Use only the settings and mechanisms supported by the supplied log.

> `$svg-diagrams` ile bu mimariyi telefonda da okunabilir bir şema olarak göster. Koşullu dönüş okunu etiketle.

The skill uses the Visualize feature for inline rendering when it is available in the Codex client. Ask for a standalone SVG if you want an editable file or your client has no inline preview. The skill itself requires no packages or API keys.

## License

[MIT](LICENSE)
