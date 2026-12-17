# 7. Testing

There are three test layers. Run them before every pull request.

| Layer | Command | What it checks |
|---|---|---|
| Engine (Python) | `cd python && python3 -m pytest -q` | 114 tests: grid and scenario loading, validation, task generation, schedule rules, the 4 original MRTA algorithms with Prioritized and CBS, the 18 paper algorithms on every sample, events, replanning, validators, plug-in loading |
| Engine in Pyodide | `cd web && npm run sync && npm run test:engine` | Loads the engine inside Pyodide in Node (the same runtime the browser uses) and runs the sample scenarios |
| Plan editor helpers | `cd web && npm run test:editor` | The TypeScript helpers behind the Plan editor (add/rename/remove robots, machines, products, events) |

Plus `cd web && npm run build` must succeed (type checks and the production build).

## Test files

| File | Covers |
|---|---|
| `python/tests/test_core.py` | Grid, BFS distances, scenario loading, ASCII import, task generation, scheduler, conflict detection |
| `python/tests/test_integration.py` | Full runs: every original MRTA with Prioritized and CBS on the static sample, the same 4 on the failure + blocked-aisle sample, a hand-calculated tiny case, the independent baseline reporting collisions; MRTA-only and MAPF-only modes; uploaded plug-ins from source |
| `python/tests/test_paper_algorithms.py` | The 18 algorithms added from the literature: valid, collision-free results and their specific behaviour |
| `python/tests/test_plan_validation.py` | Every validation error and warning the Plan editor relies on |
| `web/tests/planEdit.test.mjs` | Plan editor logic |

## What "valid" means

A run is valid (`ok: true`) only when **all** of these hold, checked by `core/validators.py` independently of the algorithm:

1. Every task is done.
2. No vertex or swap conflicts.
3. No path goes through a wall, jumps, skips a time step, moves faster than the robot's `step_cost`, enters a blocked cell, or enters a failed robot's cell.
4. No product is picked up before its previous machine has finished; no robot does two tasks at once; no machine processes two products at once.

## Reproducing the comparison tables

The tables in [Algorithms](04-algorithms.md) were produced with this loop (from the `python/` folder):

```python
import json
from bench.core import api, plugins as P

sc = json.load(open("../scenarios/busy_factory.json"))
for m in [i["id"] for i in P.catalogue()["mrta"]]:
    r = json.loads(api.run_json(json.dumps({
        "scenario": sc, "mode": "integrated",
        "mrta": {"name": m}, "mapf": {"name": "prioritized"},
        "options": {"seed": 1, "time_limit_s": 60}})))
    mt = r["metrics"]
    print(m, r["ok"], mt["makespan"], mt["collisions"], mt["runtime_ms"])
```

Swap the loop to `P.catalogue()["mapf"]` with `"mrta": {"name": "greedy"}` for the MAPF table. In the app, the **Compare** tab does the same thing with charts.
