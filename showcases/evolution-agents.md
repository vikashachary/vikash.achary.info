# EvolutionAgents: Multi-Agent Evolutionary Antenna Design

Personal project
**Stack:** Multi-agent orchestration, native C Maxwell solvers, ChromaDB, Three.js

## Outcome

- Across 6 generations, synthesized a tri-band antenna (700 MHz–3.5 GHz) with VSWR 2.5.
- Delivered a 1:1 printable blueprint and a Three.js 3D viewer. Assembly is pliers-ready in 3 minutes for $2 of copper wire.

## What I built

- A multi-agent loop in which specialized agents generate 3D antenna topologies, evaluate them against native C Maxwell solvers, and retrieve failure patterns from vector memory, closing the loop without hallucinated physics.
- Concise (under-500-token) lessons injected from ChromaDB to cut token bloat in the agent loop.
- A token-bucket governor with under 4.5 requests per minute and 80% CPU ceilings to avoid rate limits and host freezing.

[Back to portfolio](../README.md)
