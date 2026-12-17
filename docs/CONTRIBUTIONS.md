# Contributions

Factory Bench is a two-person semester project under **Prof. Pranjal Vyas**. The work was split by module at the start of the project, with a shared interface between the two halves so each person could work independently.

| | Samyak Bansal | Sambhav Jain |
|---|---|---|
| Module | Factory layout + **MAPF** (multi-agent path finding) | **MRTA** (multi-robot task allocation + scheduling) |
| Main question | *Which way does each robot drive, without collisions?* | *Which robot carries which product, and when?* |
| App window | `/mapf` | `/mrta` |

## Samyak Bansal: factory layout and MAPF

**Factory model and layout**
* Grid model of the factory floor, stations (RM, FG, machines), robot start/home cells (`core/grid.py`, `core/scenario.py`).
* Scenario JSON format, ASCII-map import and the validation rules (errors vs warnings).
* Sample factories `small_factory`, `small_factory_events`, `busy_factory`, including the blocked-aisle and robot-failure events.
* Plan editor tab (map editing: walls, stations, robot starts, map size; events).

**MAPF algorithms** (`python/bench/mapf/`)
* Low-level space-time A* with robot speeds (`step_cost`), release times and stepping aside (`lowlevel.py`).
* Baselines and classics: Independent A*, Prioritized planning, CBS.
* From the literature: EECBS, PBS, PIBT (`stepwise.py`), LaCAM, MAPF-LNS2, RHCR, traffic-flow guided PIBT, Action Dependency Graph execution.

**Checking and integration (MAPF side)**
* Collision and path validators: vertex and swap conflicts, walls, speed, blocked cells, failed-robot cells (`core/validators.py`).
* Building the MAPF problem from the schedule (legs with release times) and replaying paths to measure real arrival times (`build_problem`, `evaluate` in `core/orchestrator.py`).
* Event handling on the map: blocked aisles, failed robots as obstacles, replanning from the current positions.

**App and delivery**
* MAPF window, map view with step-by-step playback.
* In-browser Python (Pyodide worker), Vercel deployment, the Claude import converter.
* Literature review on MAPF and factory layout.

## Sambhav Jain: MRTA (task allocation and scheduling)

**Task and schedule model**
* Turning products into transport tasks, one per hop, with precedence (`core/tasks.py`).
* The scheduler: approach / carry / park legs, just-in-time arrival, machine capacity, product readiness (`core/schedule.py`).
* Robot eligibility for heterogeneous robots: payload and `can_carry` (`tasks.eligible_robots`).
* The `tools` object MRTA algorithms use to evaluate plans (`core/tools.py`).

**MRTA algorithms** (`python/bench/mrta/`)
* Baselines and classics: Greedy earliest-finish, sequential single-item Auction, Genetic algorithm, Tabu search.
* From the literature: RMCA, TeSSI, Bischoff et al., HMR-ODTA, Kalempa (MRPF), Calvo & Capitán, TA-Hybrid, Tercio, Meng et al. GA, Sun et al. GA (`_seq.py` shared helpers).

**Integration (MRTA side)**
* Using MAPF feedback (observed delays) to reallocate in the next round; reallocating tasks of a failed robot, including products left on the floor.
* Timeline validator: precedence, robot overlap, machine overlap.

**App and delivery**
* MRTA window, Gantt chart, metrics panel and the Compare tab.
* MRTA literature pack (162 sources) and the MRTA part of the literature review.

## Shared work

* Problem definition and the shared MRTA ↔ MAPF interface (ids, units, time-stamped paths, travel times, feedback) in [`docs/03-shared-interface.md`](03-shared-interface.md).
* The feedback loop in `core/orchestrator.py` (each owner wrote their side of it).
* Test suite (`python/tests/`), documentation, progress deck, demo video and voiceover.

## Tools used

The code and documents were developed with AI coding assistance (Claude), directed and reviewed by the two team members.
