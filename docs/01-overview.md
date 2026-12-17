# 1. Overview: the problem, from the basics

## The setting

A flexible factory has a few **machines** (M1, M2, ...), a **raw-material store** (RM) and a **finished-goods store** (FG). Each **product** has a **route**: the list of machines it must visit, in order, with a processing time at each one. For example, P1 goes RM → M1 → M2 → M4 → FG.

Products do not move by themselves. A fleet of **mobile robots** (AGVs, AMRs) carries them between stations. The fleet is **heterogeneous**: robots can differ in speed, in how much they can lift (payload), and in which products they are allowed to carry.

The question the project answers is: *how should the robots be organised so that all products are finished as early as possible, without robots crashing into each other, even when a robot breaks down or an aisle gets blocked?*

## Two sub-problems

That question splits naturally into two parts. Each is a research field of its own, and each is owned by one team member.

| | MRTA: Multi-Robot Task Allocation | MAPF: Multi-Agent Path Finding |
|---|---|---|
| Question | **Who** carries **what**, and in **which order**? | **Which way** does each robot drive, step by step, without collisions? |
| Input | Transport tasks, robots and their abilities, travel times | A map, each robot's start, and the list of places it must visit (with earliest start times) |
| Output | An ordered assignment of tasks to robots, and a timetable (schedule) | One time-stamped path per robot: `(x, y, t)` for every time step |
| Main metric | Makespan (time when the last product is finished) | Collisions (must be 0), total waiting, path length |
| Owner | Sambhav Jain | Samyak Bansal |

The two parts depend on each other. MRTA needs travel times to build a timetable, but the real travel time depends on traffic, which only MAPF knows. MAPF needs to know where each robot must be and when, which only MRTA knows. The bench therefore runs them in a **feedback loop** (see [Architecture](02-architecture.md)).

## Glossary

| Term | Meaning in this project |
|---|---|
| Grid / map | The factory floor as a rectangle of cells. `#` is a wall or obstacle, `.` is free floor. `x` is the column, `y` is the row, `(0, 0)` is the top-left cell. |
| Station | A named free cell: `RM`, `FG`, or a machine such as `M1`. Robots pick up and drop products there. |
| Product (job) | Something to manufacture. It has a route of machines and a processing time at each. |
| Task (transport task, hop) | One move of one product from one station to the next. A product with route `M1, M2` makes three tasks: RM→M1, M1→M2, M2→FG. Task `k` of a product can start only after task `k-1` is done and its machine has finished. |
| Time step | The unit of time. Every duration in the bench is a whole number of time steps (one step = `time_step_seconds` seconds, default 1). |
| Step cost | How many time steps a robot needs per cell. `1` is full speed, `2` is half speed. |
| Leg | One drive of one robot: approach (empty, to the pickup), carry (loaded, to the destination) or park (to its home cell while idle). |
| Makespan | The time at which the last product finishes. Smaller is better. |
| Vertex conflict | Two robots on the same cell at the same time. |
| Edge (swap) conflict | Two robots swap cells in one step (they would pass through each other). |
| Following | One robot moves into a cell that another robot leaves in the same step. This is **allowed**. |
| Event | Something that changes the factory during the run: an aisle gets blocked (and maybe unblocked later), a robot fails, a robot recovers. |
| Replanning | When an event happens, the bench freezes what has already happened and plans the rest again from the current state. |

## What the project delivers

* **One web app, two windows.** The main page runs both modules together. `/mrta` shows only the MRTA side (timetable and Gantt chart). `/mapf` shows only the MAPF side (map with moving robots). So each team member can present their module on its own while the integration is still visible.
* **Swappable algorithms.** 14 MRTA and 11 MAPF algorithms are built in, most of them based on a published paper, and you can upload your own as one Python file.
* **A test bench, not a single solver.** Every result, built-in or uploaded, goes through the same independent checks (collisions, legal moves, schedule rules), so algorithms can be compared fairly in the Compare tab.
* **Dynamic factory.** Blocked aisles, robot failures and recoveries happen during the run and trigger replanning.
* **Upload conversion with Claude.** Files that are not in the bench's format (a layout image, pseudocode, a paper's algorithm) can be converted by an LLM; the result is validated and shown for review before it is used.

## What is confirmed and what is assumed

Confirmed with the team (27 Oct 2026): the two modules are separate but interdependent; algorithms must be swappable; collisions must be avoided; the environment is dynamic; robots are heterogeneous; uploads can be converted by an LLM with validation and review; one app with separate windows.

Assumptions made by the bench (still to be confirmed by the professor): whole time steps; one product per robot at a time; machine capacity of 1; a failed robot stays on its cell as an obstacle; a robot with no work left leaves the floor. **The sample factories in `scenarios/` use made-up numbers**; they are not data from the professor.
