# 5. Scenarios: the factory file format

A **scenario** (also called a plan) is one JSON file that describes a factory: the map, the stations, the robots, the products and the events. The same format is used by the files in `scenarios/`, the Plan editor, the Import tab and the Claude converter.

## A minimal example

```json
{
  "name": "tiny example",
  "time_step_seconds": 1,
  "grid": [
    "#######",
    "#.....#",
    "#.#.#.#",
    "#.....#",
    "#######"
  ],
  "stations": {"RM": [1, 1], "M1": [3, 1], "M2": [5, 3], "FG": [1, 3]},
  "machines": {"M1": {"type": "CNC"}, "M2": {}},
  "robots": [
    {"id": "R1", "start": [5, 1], "step_cost": 1, "payload": 10},
    {"id": "R2", "start": [3, 3], "step_cost": 2, "payload": 4, "can_carry": ["P2"]}
  ],
  "products": [
    {"id": "P1", "route": ["M1", "M2"], "weight": 6, "process_time": {"M1": 4, "M2": 3}},
    {"id": "P2", "route": ["M2"], "weight": 3, "process_time": {"M2": 5}}
  ],
  "events": [
    {"t": 10, "type": "block_cells", "cells": [[3, 2]], "until": 30},
    {"t": 16, "type": "robot_failure", "robot": "R2"},
    {"t": 40, "type": "robot_recovered", "robot": "R2"}
  ]
}
```

## Field by field

| Field | Type | Required | Meaning |
|---|---|---|---|
| `name` | string | yes | Shown in the scenario picker. |
| `time_step_seconds` | number | no (1) | How many real seconds one time step means. Used only for display. |
| `grid` | list of strings | yes | One string per row, all the same length. `#` = wall or obstacle, `.` = free floor. |
| `stations` | object | yes | Station name → `[x, y]` on a free cell. Must include the raw-material store. |
| `raw_material` | string | no (`"RM"`) | Name of the raw-material station where every product starts. |
| `finished_goods` | string | no (`"FG"`) | Name of the finished-goods station. If it is missing, products end at their last machine (a warning). |
| `machines` | object | no | Machine name → `{ "type": "..." }`. The type is stored and shown but **not yet used** by any algorithm. |
| `robots[].id` | string | yes | Unique robot id. |
| `robots[].start` | `[x, y]` or station name | yes | Start cell, also the robot's home/parking cell. No two robots may share one. |
| `robots[].step_cost` | whole number ≥ 1 | no (1) | Time steps per cell: 1 = fast, 2 = half speed, and so on. |
| `robots[].payload` | number ≥ 0 | no (unlimited) | Maximum product weight it can lift. |
| `robots[].can_carry` | list of product ids or `null` | no (`null` = all) | Restricts which products this robot may carry (heterogeneous capabilities). |
| `products[].id` | string | yes | Unique product id. |
| `products[].route` | list of machine names | yes | The machines in order. **Do not** include RM or FG; they are added automatically. |
| `products[].weight` | number ≥ 0 | no (0) | Compared with robot payload. |
| `products[].process_time` | object | no | Machine → whole number of time steps. Missing entries count as 0 (a warning). |
| `events` | list | no | See below. |

## Events

| Type | Fields | Effect |
|---|---|---|
| `block_cells` | `t`, `cells: [[x, y], ...]`, `until` (optional) | From time `t` the cells are closed. If `until` is given they reopen then; otherwise they stay closed. A robot already standing there may leave. |
| `robot_failure` | `t`, `robot` | The robot stops. If it is on the floor it becomes an obstacle on its cell. If it was carrying a product, the product is left on that cell and its task is reassigned. |
| `robot_recovered` | `t`, `robot` | The robot works again and can be assigned new tasks. (Works in the engine and the Plan editor; the Claude import schema also lists it.) |

All event times are whole numbers ≥ 0. Events only apply in the integrated mode (MRTA + MAPF).

## Validation

`bench.core.scenario.validate` runs before every run and live in the Plan editor. **Errors** block the run, **warnings** do not.

Errors include: rows of different lengths, a station or robot start on a wall, a route using an unknown station or RM/FG, two robots on one start cell, `step_cost` not a whole number ≥ 1, a product no robot can carry, duplicate ids, a negative weight/payload/process time, an empty route, a station or robot not reachable from RM, a bad event.

Warnings include: a missing process time, a missing FG station, two stations on one cell, a robot whose `can_carry` is empty or names an unknown product, a blocked cell that is already a wall.

## ASCII maps

You can draw a map as text and import it (`scenario.parse_ascii`, Import tab):

```
#########
#R..1..2#
#.##.##.#
#F..3..4#
#########
```

`#` wall, `.` floor, `R` = RM, `F` = FG, digits `1`–`9` = `M1`–`M9`. Any other character is free floor, unless you give a legend that maps it to a station name.

## The sample scenarios

All three use **made-up numbers**; they are not from the professor.

| File | Robots | Products | Map | Events | Use it to show |
|---|---|---|---|---|---|
| `small_factory.json` | 3 (one at half speed, one with a small payload) | 3 (P1: M1→M2→M4, P2: M2→M3, P3: M3) | 14×9 | none | The basics |
| `small_factory_events.json` | same | same | same | aisle (9,4) blocked t=12–40; R2 fails at t=16 | Replanning |
| `busy_factory.json` | 6 | 6 | 18×11 | aisle (9,4) blocked t=15–45 | Differences between algorithms |

The P1/P2/P3 routes follow the examples in the handwritten notes; they are illustrative, not confirmed.
