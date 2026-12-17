# 3. The shared MRTA ↔ MAPF interface

This page is the contract between the two modules. As long as both sides respect it, any MRTA algorithm works with any MAPF algorithm, and each team member can change their side without breaking the other.

## Common conventions

* **Ids** are strings: robots `R1, R2, ...`, products `P1, ...`, stations `RM`, `FG`, `M1, ...`, tasks `T1, T2, ...` (numbered in product order, hop by hop).
* **Cells** are `[x, y]` (column, row) on the grid; `(0, 0)` is the top-left.
* **Time** is a whole number of time steps. Nothing uses seconds internally.
* **Travel time** of a leg = number of cells on the shortest route × the robot's `step_cost`, unless the path planner observed a longer one (then the longer one is used in the next round).

## 1. Tasks (input to MRTA)

`tools.pending_tasks()` returns a list of dicts:

```json
{"id": "T2", "product": "P1", "k": 1, "from": "M1", "to": "M2", "process": 3, "last": false}
```

* `k` is the hop index; task `k` of a product needs task `k-1` done and its machine finished.
* `process` is the processing time at the destination (0 when the destination is FG).
* `last` marks the final hop of that product.

## 2. Assignment (output of MRTA)

An **ordered** list. The order is a priority list: earlier entries are scheduled first, and a task whose predecessor is not yet scheduled is simply deferred, so any order can be decoded.

```json
[{"task": "T1", "robot": "R1"}, {"task": "T4", "robot": "R2"}, {"task": "T2", "robot": "R1"}]
```

Every pending task must appear exactly once, with a robot from `tools.eligible(task_id)`.

## 3. Schedule (built by the bench from the assignment)

`tools.schedule(assignment)` returns `{"ok", "makespan", "entries", "reason"}`. One entry per task:

```json
{
  "task": "T2", "product": "P1", "robot": "R1", "from": "M1", "to": "M2", "locked": false,
  "park":     null,
  "approach": {"start": 8,  "arrive": 12, "from": [2, 3], "to": [2, 2]},
  "carry":    {"start": 12, "arrive": 22, "from": [2, 2], "to": [10, 2]},
  "machine":  {"name": "M2", "start": 22, "end": 25}
}
```

The scheduler's rules: a robot drives empty to the pickup (approach), waits until the product is ready, carries it to the destination; a machine processes one product at a time; a robot that would wait a long time goes to its home cell (park) so it does not block an aisle. MRTA algorithms use `tools.schedule` to score candidate plans, so all of them are judged by the same timetable model.

## 4. MAPF problem (input to MAPF)

Built by the bench from the schedule (`orchestrator.build_problem`):

```json
{
  "grid": ["#.###", "#...#"],
  "t0": 0,
  "blocked": [[9, 4]],
  "goal_exempt": [],
  "robots": {"R1": {"start": [1, 0], "step_cost": 1}},
  "legs": {
    "R1": [
      {"id": "T1/approach", "task": "T1", "kind": "approach", "from": [1, 0], "to": [2, 3], "release": 0},
      {"id": "T1/carry",    "task": "T1", "kind": "carry",    "from": [2, 3], "to": [2, 2], "release": 4}
    ]
  },
  "horizon": 400
}
```

* Each robot has a **chain of legs** to drive in order (`park`, `approach`, `carry`).
* `release` is the earliest time the robot may leave the leg's start cell with the product. Before that it may wait or step aside, but it must be back on the start cell.
* `blocked` cells are currently closed (blocked aisles, and failed robots standing on the floor).

## 5. Paths (output of MAPF)

`plan(problem, state, params, tools)` returns (helper `lowlevel.pack`):

```json
{
  "paths":    {"R1": [[1, 0, 0], [1, 1, 1], [2, 1, 2]]},
  "arrivals": {"T1/approach": 4, "T1/carry": 7},
  "failed":   [],
  "conflicts": [],
  "note": "order: R1,R2,R3"
}
```

* One `(x, y, t)` per time step, with consecutive `t`, starting at the robot's position at `t0`.
* A robot moves at most one cell per step, and only every `step_cost` steps.
* `arrivals` gives the time each leg reached its goal; the bench uses these to compute the real timetable.
* `failed` lists robots the algorithm could not plan; the bench then keeps the previous round's paths or reports the failure.

## 6. Feedback (from MAPF back to MRTA)

After each round, `evaluate` compares real arrival times with the plan. If something is late, the next MRTA call receives:

```json
{"round": 1, "delays": {"T2/carry": 13, "T3/approach": 6}}
```

The values are the **observed durations** of each leg (in time steps). The same numbers are also used automatically by `tools.schedule` as minimum leg durations, so even an algorithm that ignores `feedback` gets a more realistic timetable in the next round.

## 7. State (shared snapshot for replanning)

```json
{
  "t": 16,
  "robots": {"R2": {"pos": [9, 4], "status": "failed", "available": false, "on_floor": true}},
  "tasks":  {"T5": {"status": "pending", "robot": null, "from_cell": [9, 4]}},
  "machine_free": {"M2": 25},
  "product_ready": {"P2": 19},
  "blocked": [[9, 4]]
}
```

Task status is `pending`, `carrying` or `done`. When a robot fails while carrying, its task goes back to `pending` with `from_cell` set to where the product was left.

## 8. The tools object (what every algorithm can use)

| Call | Returns |
|---|---|
| `tools.pending_tasks()` | Tasks still to do |
| `tools.eligible(task_id)` | Working robots that can carry this task (payload, `can_carry`) |
| `tools.pickup_cell(task)` | Where the product is now (station, or the cell a failed robot left it on) |
| `tools.prev_task(task)` | The previous hop of the same product |
| `tools.dist(a, b)` | Shortest walking distance in cells between two cells or station names, avoiding blocked cells |
| `tools.travel_table()` | Distance between every pair of stations |
| `tools.robot(robot_id)` | Robot data: start, step_cost, payload, can_carry |
| `tools.schedule(assignment)` | The timetable for an assignment (see section 3) |
| `tools.rng(seed)` | A seeded `random.Random`, so runs are repeatable |
| `tools.check_time()` | Call inside long loops; raises when the time limit is reached |

## 9. Checks that apply to everyone

`core/validators.py` checks every final result, whatever algorithm produced it:

* **Paths:** no walls, no time gaps, no jumps, no moving faster than `step_cost`, no entering blocked cells, no entering a failed robot's cell, no vertex or swap conflicts.
* **Timeline:** a product is never picked up before it is ready, a robot never does two tasks at once, a machine never processes two products at once.

A run is `ok` only if every task is done and both lists of issues are empty.
