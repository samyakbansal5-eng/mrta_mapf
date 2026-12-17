# 2. Architecture

## The big picture

The whole engine is plain Python (standard library only). The web app runs that same Python **inside the visitor's browser** with [Pyodide](https://pyodide.org) (Python compiled to WebAssembly). There is no backend server doing the planning; the only server code is one small route that sends uploads to Claude for conversion.

```mermaid
flowchart LR
  subgraph Browser
    UI[Next.js pages<br/>Run, Plan editor, Import, Compare,<br/>/mrta and /mapf windows]
    W[Web Worker<br/>worker.js + Pyodide]
    E[Python engine<br/>python/bench]
    UI -- postMessage --> W
    W -- calls --> E
  end
  subgraph Vercel server
    C[/api/convert/]
  end
  UI -- upload to convert --> C
  C -- Claude Haiku --> A[(Anthropic API)]
```

Why it is built this way:

* **No hosting cost for computation.** Every run uses the visitor's own CPU.
* **Uploaded algorithms are safe to run.** They execute in a Web Worker, with network access blocked by the page's Content Security Policy, a soft time limit (`tools.check_time()`) and a hard Stop button that kills the worker.
* **One source of truth.** The Python that the tests check is exactly the Python the browser runs (`npm run dev/build` copies `python/bench` into `web/public/`).

## Folder layout

```
python/bench/core      the bench itself (no algorithm logic)
  grid.py              map helpers: cells, walls, neighbours, BFS distances
  scenario.py          load a scenario JSON, ASCII-map import, validation (errors and warnings)
  tasks.py             turn products into transport tasks (one per hop)
  state.py             the live state: robot positions and status, task status, machine and product times
  tools.py             the read-only "tools" object every algorithm receives
  schedule.py          turn an ordered assignment into a timetable (approach, carry, park, machine times)
  orchestrator.py      the MRTA <-> MAPF feedback loop and event-driven replanning
  validators.py        independent checks: collisions, legal paths, legal timeline
  plugins.py           find built-in algorithms, load uploaded ones, list the catalogue
  api.py               JSON entry points used by the browser worker
python/bench/mrta      14 task-allocation algorithms (+ _seq.py, shared sequence helpers)
python/bench/mapf      11 path-finding algorithms (+ lowlevel.py space-time A*, stepwise.py PIBT core)
python/tests           pytest suite (114 tests)
scenarios/             sample factories (made-up numbers)
plugins-examples/      templates to copy when writing your own algorithm
web/                   Next.js app (this folder is the Vercel root)
  app/                 pages: / (all tabs), /mrta, /mapf, /api/convert
  components/          RunTab, EditorTab, ImportTab, CompareTab, MapView, Gantt, Playback, Metrics, ...
  lib/                 engine.ts (talks to the worker), planEdit.ts (editor logic), prompts.ts (Claude prompts), ...
  public/worker.js     the Web Worker that loads Pyodide and the engine
  scripts/sync.mjs     copies python/bench and the Pyodide runtime into web/public before dev/build
```

## One run, step by step

`api.run_json(request)` is the single entry point. A request names a scenario, a mode (`integrated`, `mrta_only` or `mapf_only`), one MRTA algorithm, one MAPF algorithm, their parameters and options (seed, time limit, number of feedback rounds).

1. **Load and validate** the scenario (`scenario.load`, `scenario.validate`). Any error stops the run with a readable message.
2. **Make tasks** from the products (`tasks.make_tasks`): RM → first machine → ... → FG.
3. **Plan a segment** (`orchestrator.plan_segment`), which is the feedback loop:
   1. MRTA: `allocate(...)` returns an ordered list of `{task, robot}`.
   2. Schedule: `tools.schedule(assignment)` turns it into a timetable: when each robot leaves, arrives, and when each machine starts and ends.
   3. Build the MAPF problem (`build_problem`): every robot gets a chain of **legs**, each with a start cell, a goal cell and a **release time** (the earliest moment it may pick up).
   4. MAPF: `plan(...)` returns time-stamped paths.
   5. Evaluate (`evaluate`): replay the paths, find the real arrival times, recompute machine times, and measure how much later things happen than MRTA planned.
   6. If paths caused delays, the observed leg durations are fed back as `feedback` and as longer travel times, and MRTA plans again. This repeats until nothing is late, or the round limit (`max_rounds`, default 12; MRTA re-allocates in the first `mrta_rounds`, default 2) is reached.
4. **Events.** If an event (blocked aisle, failure, recovery) happens before the segment ends, the bench keeps only what happened up to that moment (`advance`), applies the event (`apply_event`), and plans a new segment from there. A robot that was carrying a product when it failed leaves the product on its cell, and another robot picks it up from there.
5. **Check everything** (`validators`): collisions, walls, jumps, speed, blocked cells, failed-robot cells, machine overlaps, precedence. These checks do not trust the algorithm.
6. **Return** one JSON result: `ok`, `makespan`, the timeline, the paths, issues, log, rounds, events and metrics (makespan, tasks done, collisions, rule violations, moves, waits, replans, runtime).

```mermaid
sequenceDiagram
  participant O as Orchestrator
  participant M as MRTA algorithm
  participant S as Scheduler
  participant P as MAPF algorithm
  participant V as Validators
  O->>M: allocate(scenario, travel times, state, feedback)
  M-->>O: ordered task -> robot list
  O->>S: schedule(assignment)
  S-->>O: timetable (legs with release times)
  O->>P: plan(problem: legs, blocked cells, horizon)
  P-->>O: paths (x, y, t)
  O->>O: evaluate: real arrival times vs plan
  alt paths made things late
    O->>M: allocate again with feedback (observed delays)
  end
  O->>V: check paths + timeline
  V-->>O: issues (should be empty)
```

## The three modes

| Mode | What runs | Used by |
|---|---|---|
| `integrated` | MRTA + MAPF + feedback loop + events | Main Run tab, Compare tab |
| `mrta_only` | MRTA + scheduler with shortest-path travel times, no paths, no events | MRTA window (`/mrta`) |
| `mapf_only` | A fixed greedy MRTA plan, then the chosen MAPF algorithm once | MAPF window (`/mapf`) |

## The web app

| Tab / page | What it does |
|---|---|
| **Run** | Pick a scenario, an MRTA and a MAPF algorithm, set their parameters, run. Shows the map with playback, the Gantt chart, metrics, the event log, the feedback rounds and a "How it works" panel with the papers for each algorithm. |
| **Plan editor** | Edit a copy of a scenario or start a blank one: robots, machines, products and routes, events, walls, map size. Live validation with the same Python checks. Saved plans stay in the browser. |
| **Import** | Upload `.json`, `.py`, an ASCII map, or anything else (image, PDF, pseudocode) to be converted by Claude. "Treat my upload as: Scenario / Algorithm". Every result is validated and shown for review first. |
| **Compare** | Run several algorithm pairs on the same scenario and compare metrics side by side. |
| **About** | Short explanation of the app. |
| `/mrta`, `/mapf` | One module on its own, with its own algorithm picker and metrics. |

The Claude converter (`web/app/api/convert/route.ts`) uses Claude Haiku 5.5 with low effort and thinking off (the cheapest setting), treats the uploaded content as data only, and returns JSON that the browser validates before showing it. Without `ANTHROPIC_API_KEY` it answers 501 and the deterministic importers still work.
