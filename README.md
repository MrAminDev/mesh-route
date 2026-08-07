# Mesh Route

A wireless mesh network simulator — drag nodes around a canvas, each with a radio range. Nodes only "hear" each other inside that range, same idea as a Zigbee or BLE mesh. Pick a source and a target and watch a packet find its way there hop by hop.

## Preview

![preview](preview.png)

## What it does

- Nodes reconnect live as you drag them — the reachability graph rebuilds every frame based on distance vs. the range slider
- Finds the shortest path (fewest hops) between any two nodes with plain BFS over that graph
- Animates a packet traveling the path edge by edge instead of just drawing a static line
- If no path exists at the current range, it says so instead of silently failing
- Double-click a node to remove it, "Scatter" to reshuffle the layout

## Model

Unweighted BFS — shortest by hop count, not by physical distance or link quality. It's modeling reachability as a simple radius, not actual RF propagation (multipath, interference, obstacles are all out of scope).

## Tech

Vanilla HTML/CSS/JS, rendered on a `<canvas>`. No dependencies, no build step.

## Why

Built alongside coursework on wireless protocols and IoT — wanted to see multi-hop routing happen visually instead of just reading about mesh topologies.

## Run it

```bash
npx serve .
```

## License

MIT

