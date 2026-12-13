<h1 align="center">
  <img src="assets/logo.svg" alt="SVG Diagrams" width="470">
</h1>

<p align="center"><strong>Draw the system behind the explanation.</strong></p>
<p align="center">A Codex skill for drawing readable SVG diagrams of architecture, execution paths, and changing system behavior.</p>
<p align="center"><a href="#install">Install</a> · <a href="#use">Use</a> · <a href="examples/">Examples</a> · <a href="SKILL.md">Skill</a> · <a href="LICENSE">MIT</a></p>

## Install

From the project where you use Codex, run the [Skills CLI](https://github.com/vercel-labs/skills#install-a-skill) with Node.js 22.20 or later:

```sh
npx skills add burakkilic11/svg-diagrams --skill svg-diagrams -a codex
```

Add `-g` for all projects. For installation from inside Codex, ask:

> Use `$skill-installer` to install the skill at path `.` from `https://github.com/burakkilic11/svg-diagrams` and name it `svg-diagrams`.

For a manual install, copy [`SKILL.md`](SKILL.md) and the [`assets/`](assets/) directory into `.agents/skills/svg-diagrams/` in your project or `~/.agents/skills/svg-diagrams/` for all projects. See the [Codex skill documentation](https://learn.chatgpt.com/docs/build-skills).

## Use

> Use `$svg-diagrams` to show how an inference request moves from the API server through the scheduler to the GPU. Use the attached log to label the configured limits and backends.

<p align="center">
  <img src="examples/request-flow.svg" width="480" alt="An inference request moves from the API server to the scheduler and GPU.">
</p>

| To explain | The skill draws |
| --- | --- |
| How work moves through a system | [Execution flow](examples/#execution-flow) with directional arrows and labeled loops |
| How parts are organized and connected | [Topology](examples/#shared-topology) with nested groups and shared connections |
| What changes between two modes | [Mode comparison](examples/#mode-comparison) with fixed components and a changing route |

For multi-view explanations, the skill finishes and checks the overview before drawing the details. It keeps the same component names and color meanings across views and checks label space at narrow widths.

Inline diagrams use Visualize when the Codex client supports it. You can also ask for a standalone, editable `.svg` file.

## Repository layout

```text
SKILL.md    Instructions Codex loads
assets/     Logo, icon, and reusable diagram templates
examples/   Prompts and standalone diagram previews
LICENSE     MIT license
```

For a new example or fix, include the prompt and what the diagram should show. Check labels at desktop and narrow widths, and test both states when the example has a mode switch.
