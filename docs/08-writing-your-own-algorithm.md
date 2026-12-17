# 8. Writing your own algorithm

An algorithm is **one Python file** that uses only the standard library. It has an `INFO` dict and one function. Templates: `plugins-examples/mrta_example_nearest_robot.py` and `plugins-examples/mapf_example_prioritized_by_speed.py`.

## MRTA plug-in

```python
INFO = {
    "name": "Nearest robot (example)",
    "module": "mrta",
    "description": "Gives each task to the eligible robot whose start cell is closest to the pickup point.",
    "params": {"seed": {"type": "int", "min": 0, "max": 99999, "default": 1}},
    # optional, shown in the "How it works" panel:
    "about": "A few plain sentences on how it works.",
    "papers": [{"title": "...", "authors": "...", "year": 2020, "venue": "...", "url": "..."}],
    "fidelity": "What was simplified compared with the paper.",
}

def allocate(scenario, travel_times, state, feedback, params, tools):
    assignment = []
    for t in sorted(tools.pending_tasks(), key=lambda t: (t["k"], t["id"])):
        tools.check_time()
        options = tools.eligible(t["id"])
        pick = tools.pickup_cell(t)
        best = min(options, key=lambda r: (tools.dist(tuple(tools.robot(r)["start"]), pick), r))
        assignment.append({"task": t["id"], "robot": best})
    return assignment
```

Rules: return every pending task exactly once, each with an eligible robot. Use `tools.schedule(candidate)["makespan"]` to score a candidate plan. `feedback` is `{}` in the first round and `{"round", "delays"}` afterwards (see [Shared interface](03-shared-interface.md#6-feedback-from-mapf-back-to-mrta)).

## MAPF plug-in

```python
INFO = {"name": "My planner", "module": "mapf", "description": "...", "params": {}}

from bench.mapf import lowlevel as L
from bench.core.validators import find_conflicts

def plan(problem, state, params, tools):
    L.prepare(problem)
    vc, ec, paths, arrivals, failed, hcache = set(), set(), {}, {}, [], {}
    for rid in sorted(problem["legs"]):                       # your ordering idea goes here
        res = L.plan_chain(problem, rid, vc, ec, hcache, tools.check_time)
        if res is None:
            failed.append(rid); continue
        paths[rid], arr = res
        arrivals.update(arr)
        L.reserve(paths[rid], vc, ec)                           # later robots avoid these cells/times
    return L.pack(paths, arrivals, failed, find_conflicts(paths), "my note")
```

Helpers in `bench.mapf.lowlevel`: `st_astar` (space-time A* for one leg), `plan_chain` (all legs of one robot), `reserve` (add a path to the reservation tables), `pack` (build the return value). `bench.mapf.stepwise` has the PIBT step function used by PIBT, LaCAM, RHCR and traffic-flow.

## Using it

* **In the app:** Import tab → drop the `.py` file → it is checked (`api.check_plugin_json`) and appears in the algorithm dropdowns. Files in another shape (pseudocode, a paper PDF, a screenshot) can be converted by Claude with "Treat my upload as: Algorithm"; you review the generated code first.
* **As a built-in:** put the file in `python/bench/mrta/` or `python/bench/mapf/` (file name = id), add the id to the `BUILTIN` list in `python/bench/core/plugins.py`, and add a test in `python/tests/`. `test_every_builtin_documents_its_papers` checks that its `INFO` has `about`, `papers` and `fidelity`.

Uploaded code runs only in a Web Worker in the visitor's own browser, with network access blocked by the page's Content Security Policy, a soft time limit and a hard Stop button.
