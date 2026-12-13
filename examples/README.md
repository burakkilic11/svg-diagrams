# SVG Diagrams examples

Copy one of the prompts into Codex after [installing the skill](../README.md#install).

## Execution flow

> Use `$svg-diagrams` to show how an inference request moves through an API server, a scheduler, and a GPU. Draw that sequence as a standalone SVG.

![An inference request moves through an API server and a scheduler to a GPU.](request-flow.svg)

## Shared topology

> Use `$svg-diagrams` to draw a shared ingress connected to two service groups. Each group contains two instances, and both groups use the same cache. Show the groups and their shared connections.

![Two service groups, each with two instances, share an ingress and a cache.](service-topology.svg)

## Mode comparison

> Use `$svg-diagrams` to compare a request sent through a queue with a request sent directly to the worker. Keep the components in the same positions and highlight the active path when I switch modes.

The [interactive template](../assets/mode-switch.html) uses one SVG for both paths and updates the route and its short explanation together. Opening the template as source on GitHub shows the markup. Codex renders the interactive version on a supported chat surface.
