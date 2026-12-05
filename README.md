# Anti Rogue Agents

An animated visualization prototype. It shows a network of agents that transact with each other and with outside accounts and services, and how groups of agents that follow a suspicious pattern surface in that network over time.

**Live page:** https://syandong.github.io/anti-rogue-agents/

## No real data, no real method

Everything on the page is made up. The agents, the transactions, and the timing are generated at random, and every run draws a new network. The page does not run a detection method either: the "detections" are scheduled by the same simulation. Nothing here describes a real system, real agents, or a real way of finding rogue agents.

## What you see

- Each dot is a node, and each line joins two nodes that have transacted. Agents are blue. The nodes outside the network (bank accounts, exchanges, mixers, bridges) each have their own color.
- Each transaction travels along its line as a small particle. A dot flashes when it sends or receives, so busy agents glow brighter.
- When a rogue pattern is detected, its agents turn red, swell and blink, then fade out as they are removed.
- The side panel charts transactions over time and lists the patterns detected so far. Open a pattern to see its cases, and a case to see its agents.

The eight patterns (fan-out, fan-in, gather-scatter, scatter-gather, simple cycle, random, bipartite, stack) are as defined in Altman et al. (2023), "Realistic Synthetic Financial Transactions for Anti-Money Laundering Models".

## How to move around

- Scroll to zoom and drag to pan.
- Double-click, or press Reset view, to bring the whole graph back.
- Point at a dot to light up its links.
- Untick "Show side panel" to give the graph the whole page.
