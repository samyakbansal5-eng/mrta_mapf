# 4. Algorithms

The bench has **14 MRTA** and **11 MAPF** algorithms built in. Any MRTA algorithm can be paired with any MAPF algorithm. Each one is a single Python file with an `INFO` dict (name, description, parameters, how it works, papers, fidelity) and one function:

* MRTA: `allocate(scenario, travel_times, state, feedback, params, tools)` returns an ordered `[{"task", "robot"}]` list.
* MAPF: `plan(problem, state, params, tools)` returns `{"paths", "arrivals", "failed", "conflicts", "note"}`.

The text in this page is generated from the same `INFO` dicts the app shows in its "How it works" panel, so the app and the docs say the same thing.

**"How close to the paper"** matters for the viva: several algorithms are *inspired by* a paper rather than a full reproduction, because the scenario format cannot yet express deadlines, battery, cooperative tasks or alternative machines. Each entry says exactly what was simplified.

## Sample results on `busy_factory`

Measured on 17 Dec 2026 on the `main` branch with `scenarios/busy_factory.json` (6 robots, 6 products, 18×11 map, one aisle blocked from t=15 to t=45), seed 1, time limit 60 s. Runtimes are from a Linux container in CPython; in the browser (Pyodide) expect them to be a few times slower. These are **made-up sample numbers** for comparison only.

**All MRTA algorithms, each with Prioritized planning for MAPF:**

| MRTA | Valid | Makespan | Collisions | Runtime (ms) |
|---|---|---|---|---|
| greedy | yes | 92 | 0 | 120 |
| auction | yes | 140 | 0 | 181 |
| genetic | yes | 92 | 0 | 732 |
| tabu | yes | 92 | 0 | 2566 |
| rmca | yes | **90** | 0 | 637 |
| tessi | yes | 101 | 0 | 162 |
| bischoff | yes | 92 | 0 | 556 |
| hmr_odta | yes | **90** | 0 | 46 |
| kalempa | yes | 99 | 0 | 124 |
| calvo | yes | 97 | 0 | 164 |
| ta_hybrid | yes | 130 | 0 | 132 |
| tercio | yes | 105 | 0 | 107 |
| meng_ga | yes | 118 | 0 | 1608 |
| sun_ga | yes | 92 | 0 | 480 |

**All MAPF algorithms, each with Greedy for MRTA:**

| MAPF | Valid | Makespan | Collisions | Waits | Runtime (ms) | Note |
|---|---|---|---|---|---|---|
| independent | **no** | 90 | 20 | 104 | 21 | baseline: ignores other robots on purpose |
| prioritized | yes | 92 | 0 | 101 | 118 | |
| cbs | yes | 94 | 0 | 121 | 10239 | hit its node limit and fell back to prioritized |
| eecbs | yes | 93 | 0 | 107 | 185 | |
| pbs | yes | 96 | 0 | 164 | 394 | |
| pibt | yes | 93 | 0 | 134 | 53 | |
| lacam | yes | **89** | 0 | 125 | 62 | |
| lns2 | yes | 93 | 0 | 111 | 51 | |
| rhcr | yes | 112 | 0 | 128 | 310 | |
| traffic_flow | yes | 101 | 0 | 124 | 185 | |
| adg | yes | 124 | 0 | 275 | 415 | includes simulated random delays (robust execution) |

How to read this: the independent planner shows how many collisions the problem has if nobody coordinates (20). Every coordinating planner brings that to 0; they differ in how much waiting they need and how fast they are. Exact CBS is too slow for this many shared aisles, which is why EECBS and LaCAM exist.

To reproduce, run the Compare tab in the app, or the loop in [Testing](07-testing.md#reproducing-the-comparison-tables).

## MRTA: task allocation and scheduling

| id | name | one-line summary |
|---|---|---|
| `greedy` | Greedy earliest-finish | Takes tasks hop by hop and gives each one to the eligible robot that would finish it earliest. |
| `auction` | Auction (sequential single-item) | Market-based: each round every robot bids its own route cost for every open task; the cheapest bid wins. |
| `genetic` | Genetic algorithm | Evolves a priority order of tasks plus a robot for each task, minimising makespan. |
| `tabu` | Tabu search | Starts from the greedy plan and repeatedly tries moving a task to another robot or swapping two tasks in the order, avoiding recently tried moves. |
| `rmca` | RMCA (regret-based marginal-cost insertion) | Inserts tasks one at a time at the cheapest place in some robot's sequence, always handling first the task that would hurt most if it lost its best place. |
| `tessi` | TeSSI (temporal sequential single-item auction) | Auction in rounds: each robot bids its new makespan after fitting the task into the best slot of its timetable; the lowest bid wins. |
| `bischoff` | Constructive + relocate heuristic (Bischoff et al.) | Builds a plan by repeatedly adding the executable task that raises the cost least, then improves it by moving single tasks to better places. |
| `hmr_odta` | HMR-ODTA style online auction (heterogeneous classes) | Tasks arrive in order and are auctioned one by one; robots are grouped into classes by speed and payload, bids are lateness penalties with efficiency and energy as tie-breaks. |
| `kalempa` | Priority dispatch with fault recovery (MRPF) | Serves the most critical job first and gives it to the nearest available robot; a failed robot's job goes to the nearest healthy robot. |
| `calvo` | Lexicographic queue builder (Calvo & Capitán) | Builds each robot's queue greedily, ranking candidate tasks lexicographically by makespan, then waiting time, then travel; robots are filtered by capability first. |
| `ta_hybrid` | TA-Hybrid style tour splitting | Treats task assignment as one travelling-salesman tour through all tasks, then cuts the tour into one sequence per robot. |
| `tercio` | Tercio style assign-then-sequence | Splits the problem in two: first decide which robot gets which tasks (balancing workload), then order each robot's tasks with a fast list scheduler, and repeat with a tighter bound. |
| `meng_ga` | Improved GA for multi-AGV job shops (Meng et al.) | Genetic algorithm on the operation sequence; the transport robot for each job is chosen while decoding as the one that can reach it earliest; near-duplicate individuals are replaced to keep diversity. |
| `sun_ga` | Hybrid GA with conflict-free routing (Sun et al.) | A genetic algorithm decides which robot carries each job; collision-free routes are then found on a time-window map. Pair it with a collision-avoiding MAPF algorithm. |

### `greedy`: Greedy earliest-finish

**In one line.** Takes tasks hop by hop and gives each one to the eligible robot that would finish it earliest.

**How it works.** Tasks are taken hop by hop (first hops of all products, then second hops, and so on). Each task goes to the capable robot that would finish carrying it earliest, given the tasks it already has. Simple, fast and a good baseline; it never reconsiders an earlier choice.

**How close to the paper.** A textbook greedy rule; the paper is the standard reference for how MRTA problems are classified (this one is single-task robots, single-robot tasks, time-extended assignment).

**Papers.**

- B. P. Gerkey, M. J. Matarić (2004). *A Formal Analysis and Taxonomy of Task Allocation in Multi-Robot Systems*. International Journal of Robotics Research 23(9). https://cse-robotics.engr.tamu.edu/dshell/cs689/papers/gerkey04formal.pdf

Source: [`python/bench/mrta/greedy.py`](../python/bench/mrta/greedy.py)


### `auction`: Auction (sequential single-item)

**In one line.** Market-based: each round every robot bids its own route cost for every open task; the cheapest bid wins.

**How it works.** A market-based method. In each round every robot computes a bid for every open task: the time at which it would finish that task if it were added to the end of its queue. The single cheapest bid over all tasks and robots wins, the winner adds the task, and the next round starts. Sequential single-item auctions are simple, can run decentralised, and have proven quality bounds for some objectives.

**How close to the paper.** Standard sequential single-item auction with finish-time bids; tasks are appended to the end of a robot's queue (see TeSSI for insertion bids).

**Papers.**

- S. Koenig et al. (2006). *The Power of Sequential Single-Item Auctions for Agent Coordination*. AAAI 2006. https://cdn.aaai.org/AAAI/2006/AAAI06-266.pdf
- M. B. Dias, R. Zlot, N. Kalra, A. Stentz (2006). *Market-Based Multirobot Coordination: A Survey and Analysis*. Proceedings of the IEEE 94(7). https://publications.ri.cmu.edu/storage/publications/pub_files/2006/7/01677943-1.pdf

Source: [`python/bench/mrta/auction.py`](../python/bench/mrta/auction.py)


### `genetic`: Genetic algorithm

**In one line.** Evolves a priority order of tasks plus a robot for each task, minimising makespan.

**How it works.** A genetic algorithm keeps a population of candidate plans. Each candidate is a priority order of all tasks plus a robot for every task. Candidates are scored by the makespan of the schedule they produce; the best ones are kept, combined (crossover) and randomly changed (mutation) for a number of generations. The greedy plan is included in the first population, so the result is never worse than greedy.

**How close to the paper.** A general GA in the style of the machine-and-AGV scheduling literature; not a reproduction of one specific paper.

**Parameters** (editable in the Run tab):

- `population` (int, default `30`, range 6 to 200)
- `generations` (int, default `40`, range 1 to 500)
- `mutation` (float, default `0.2`, range 0.0 to 1.0)
- `seed` (int, default `1`, range 0 to 99999)

**Papers.**

- F. Werner (2011). *Genetic Algorithms for Shop Scheduling Problems: A Survey*. Preprint, Otto-von-Guericke-Universität Magdeburg. https://wasd.urz.uni-magdeburg.de/werner/preprints/p11-31.pdf

Source: [`python/bench/mrta/genetic.py`](../python/bench/mrta/genetic.py)


### `tabu`: Tabu search

**In one line.** Starts from the greedy plan and repeatedly tries moving a task to another robot or swapping two tasks in the order, avoiding recently tried moves.

**How it works.** Tabu search starts from the greedy plan and repeatedly applies the best small change: move one task to another robot, or swap two neighbouring tasks in the order. Recently used moves are 'tabu' for a few iterations so the search does not cycle back, unless a tabu move would beat the best plan found so far.

**How close to the paper.** A general tabu search with reassign and swap moves; the paper is a representative use of tabu search for transport-robot scheduling.

**Parameters** (editable in the Run tab):

- `iterations` (int, default `80`, range 1 to 1000)
- `tenure` (int, default `7`, range 1 to 50)
- `seed` (int, default `1`, range 0 to 99999)

**Papers.**

- J. Hurink, S. Knust (2005). *Tabu Search Algorithms for Job-Shop Problems with a Single Transport Robot*. European Journal of Operational Research 162(1). https://research.utwente.nl/files/5112851/1579.pdf

Source: [`python/bench/mrta/tabu.py`](../python/bench/mrta/tabu.py)


### `rmca`: RMCA (regret-based marginal-cost insertion)

**In one line.** Inserts tasks one at a time at the cheapest place in some robot's sequence, always handling first the task that would hurt most if it lost its best place.

**How it works.** Each robot keeps an ordered sequence of tasks. For every unassigned task the method computes the marginal cost of inserting it at every position of every capable robot's sequence (cost = makespan of the resulting schedule, which already includes travel from the path model). The regret of a task is how much worse its second-best option is than its best one. The task with the largest regret is inserted first, because delaying it would cost the most. An optional improvement phase (large neighbourhood search) removes a few tasks and re-inserts them with the same rule, keeping the result if it is not worse.

**How close to the paper.** Regret insertion (relative regret, the variant the paper found best) and the LNS improvement loop with random and worst removal. Differences: our robots carry one product at a time (the paper allows capacity C), cost is the bench's makespan instead of total travel delay, and paths are planned afterwards by your MAPF choice rather than inside the insertion.

**Parameters** (editable in the Run tab):

- `regret` (choice, default `relative`, one of ['relative', 'absolute'])
- `lns_iterations` (int, default `20`, range 0 to 500)
- `remove_n` (int, default `2`, range 1 to 10)
- `max_positions` (int, default `6`, range 1 to 50)
- `seed` (int, default `1`, range 0 to 99999)

**Papers.**

- Z. Chen, J. Alonso-Mora, X. Bai, D. D. Harabor, P. J. Stuckey (2021). *Integrated Task Assignment and Path Planning for Capacitated Multi-Agent Pickup and Delivery*. IEEE Robotics and Automation Letters 6(3). https://arxiv.org/pdf/2110.14891

Source: [`python/bench/mrta/rmca.py`](../python/bench/mrta/rmca.py)


### `tessi`: TeSSI (temporal sequential single-item auction)

**In one line.** Auction in rounds: each robot bids its new makespan after fitting the task into the best slot of its timetable; the lowest bid wins.

**How it works.** An auctioneer offers all unassigned tasks. Every robot tries each task at every position of its own timetable (a temporal network of travel and processing times) and bids the makespan it would have after the insertion. The single lowest bid over all tasks and robots wins; the winner inserts the task, and the next round starts. TeSSIduo bids a mix of makespan and travel distance instead. Compared with a plain sequential auction that only appends tasks, inserting into the timetable lets robots fill idle gaps, which matters when products wait for machines.

**How close to the paper.** Auction rounds and insertion-based bids as in the paper's Algorithms 1-3. The robot's timetable is evaluated with the bench's schedule builder (machines, product order) instead of a Floyd-Warshall temporal network; our tasks have no time windows, so the window checks are not needed.

**Parameters** (editable in the Run tab):

- `bid` (choice, default `makespan (TeSSI)`, one of ['makespan (TeSSI)', 'makespan+distance (TeSSIduo)'])
- `alpha` (float, default `0.5`, range 0.0 to 1.0)
- `max_positions` (int, default `6`, range 1 to 50)

**Papers.**

- E. Nunes, M. Gini (2015). *Multi-robot Auctions for Allocation of Tasks with Temporal Constraints*. AAAI 2015. https://www-users.cs.umn.edu/~gini/papers/Nunes2015aaai.pdf
- S. Koenig et al. (2006). *The Power of Sequential Single-Item Auctions for Agent Coordination*. AAAI 2006. https://cdn.aaai.org/AAAI/2006/AAAI06-266.pdf

Source: [`python/bench/mrta/tessi.py`](../python/bench/mrta/tessi.py)


### `bischoff`: Constructive + relocate heuristic (Bischoff et al.)

**In one line.** Builds a plan by repeatedly adding the executable task that raises the cost least, then improves it by moving single tasks to better places.

**How it works.** Constructive phase: a task is executable once its predecessor (the previous hop of the same product) is planned. In every step the heuristic tries each executable task at the end of each capable robot's sequence and keeps the cheapest increase of the objective. Improvement phase: the relocate neighbourhood moves one task to any position in any capable robot's sequence; the best move is taken if it improves the plan and keeps the precedence graph acyclic (no two robots waiting for each other). Built for heterogeneous robots (different speeds) and precedence constraints, and very fast (hundredths of a second in the paper).

**How close to the paper.** Algorithm 1 (constructive) and Algorithm 2 (relocate improvement) with objectives J1 (makespan) and J2 (average finish time). Not modelled: cooperative tasks that need two robots at once, because our scenario format has no such tasks yet.

**Parameters** (editable in the Run tab):

- `objective` (choice, default `makespan`, one of ['makespan', 'average'])
- `improve_iterations` (int, default `30`, range 0 to 200)

**Papers.**

- E. Bischoff, F. Meyer, J. Inga, S. Hohmann (2020). *Multi-Robot Task Allocation and Scheduling Considering Cooperative Tasks and Precedence Constraints*. IEEE SMC 2020. https://arxiv.org/pdf/2005.03902

Source: [`python/bench/mrta/bischoff.py`](../python/bench/mrta/bischoff.py)


### `hmr_odta`: HMR-ODTA style online auction (heterogeneous classes)

**In one line.** Tasks arrive in order and are auctioned one by one; robots are grouped into classes by speed and payload, bids are lateness penalties with efficiency and energy as tie-breaks.

**How it works.** Requests enter a global queue in the order they become available. Each request is auctioned by a round-robin auctioneer (classes of robots take turns, then robots within a class). Every capable robot bids by appending the request to its own timetable: the bid is the lateness penalty max(0, completion - due date), then lower efficiency loss, then less energy used so far. The winning robot updates its timetable. The method was designed for a team with several robot classes that differ in speed, capacity and energy, which is exactly the heterogeneous case.

**How close to the paper.** Inspired by the paper. Our scenarios have no due dates, so a due date is derived for each task as its earliest possible finish times (1 + slack). Energy is approximated by distance driven so far. Charging and the paper's temporal-network repair are not modelled.

**Parameters** (editable in the Run tab):

- `slack` (float, default `0.5`, range 0.0 to 5.0)

**Papers.**

- A. Verma, A. Gautam, T. Duhan, V. S. Shekhawat, S. Mohan (2025). *HMR-ODTA: Online Diverse Task Allocation for a Team of Heterogeneous Mobile Robots*. arXiv preprint. https://arxiv.org/pdf/2505.08419

Source: [`python/bench/mrta/hmr_odta.py`](../python/bench/mrta/hmr_odta.py)


### `kalempa`: Priority dispatch with fault recovery (MRPF)

**In one line.** Serves the most critical job first and gives it to the nearest available robot; a failed robot's job goes to the nearest healthy robot.

**How it works.** Jobs get a priority class (Minor, Normal, Major, Critical). Whenever a robot becomes free, the highest-priority waiting job is dispatched to the nearest available robot. A higher-priority job may preempt a lower one at the end of its current stage. When a robot fails it is sent to maintenance and the nearest available robot takes over its job. The method was demonstrated on a real small warehouse with three robots and compared with CBS-TA and ECBS-TA.

**How close to the paper.** Inspired by the paper. Priority = remaining processing work of the product (Critical = most work left), since our scenarios have no priority field. Fault recovery uses the bench's own replanning: after a robot_failure event the plug-in is called again without the failed robot. Preemption inside a running transport is not modelled.

**Papers.**

- V. C. Kalempa, L. Piardi, M. Limeira, A. S. de Oliveira (2021). *Multi-Robot Preemptive Task Scheduling with Fault Recovery: A Novel Approach to Automatic Logistics of Smart Factories*. Sensors 21(19). https://pmc.ncbi.nlm.nih.gov/articles/PMC8512959

Source: [`python/bench/mrta/kalempa.py`](../python/bench/mrta/kalempa.py)


### `calvo`: Lexicographic queue builder (Calvo & Capitán)

**In one line.** Builds each robot's queue greedily, ranking candidate tasks lexicographically by makespan, then waiting time, then travel; robots are filtered by capability first.

**How it works.** In every iteration the heuristic computes the current makespan, selects the robots capable of each remaining task, and ranks all (task, robot) options with a lexicographic key: resulting makespan first, then deadline delay, then the robot's waiting time, then travel. The best option is appended to that robot's queue. When the mission changes (a new task, a robot failure) the paper repairs the plan first by reducing waiting times and only reassigns if needed. Designed for heterogeneous robots with different capabilities and long missions with battery limits.

**How close to the paper.** Inspired by the paper's heuristic planner. Kept: capability filter (our can_carry and payload), lexicographic ranking. Not modelled: batteries and recharging, deadlines (no due dates in our scenarios), coalitions and the repair-first replanning (the bench replans from scratch after events).

**Papers.**

- Á. Calvo, J. Capitán (2025). *Heterogeneous Multi-robot Task Allocation for Long-Endurance Missions in Dynamic Scenarios*. IEEE Transactions on Robotics 41 (arXiv 2024). https://arxiv.org/pdf/2411.02062

Source: [`python/bench/mrta/calvo.py`](../python/bench/mrta/calvo.py)


### `ta_hybrid`: TA-Hybrid style tour splitting

**In one line.** Treats task assignment as one travelling-salesman tour through all tasks, then cuts the tour into one sequence per robot.

**How it works.** TA-Hybrid builds a graph whose vertices are the robots and the tasks; the cost of going from task a to task b is the empty drive from a's drop-off to b's pickup plus carrying b. A single tour through all vertices (a Hamiltonian cycle found with a TSP solver) is split into one sequence per robot, which balances work and keeps empty driving short. Paths are then planned with a MAPF solver. The paper's main objective is makespan, with release times respected at pickups.

**How close to the paper.** Simplified: the tour is built with a precedence-aware nearest-neighbour rule plus 2-opt (the paper uses the LKH-3 solver), and the cut points are chosen by local search on the bench's makespan. The path-planning half (ICBS and min-cost flow) is replaced by whichever MAPF algorithm you pick.

**Parameters** (editable in the Run tab):

- `two_opt_rounds` (int, default `5`, range 0 to 50)
- `split_rounds` (int, default `40`, range 0 to 200)

**Papers.**

- M. Liu, H. Ma, J. Li, S. Koenig (2019). *Task and Path Planning for Multi-Agent Pickup and Delivery*. AAMAS 2019. https://idm-lab.org/bib/abstracts/papers/aamas19a.pdf

Source: [`python/bench/mrta/ta_hybrid.py`](../python/bench/mrta/ta_hybrid.py)


### `tercio`: Tercio style assign-then-sequence

**In one line.** Splits the problem in two: first decide which robot gets which tasks (balancing workload), then order each robot's tasks with a fast list scheduler, and repeat with a tighter bound.

**How it works.** Tercio was designed for scheduling robot teams in manufacturing work cells in seconds. Its idea is a decomposition: an outer step assigns tasks to robots (in the paper with a mixed-integer program that minimises workload under a makespan bound), and an inner step sequences each robot's tasks with a fast, polynomial-time list scheduler that respects temporal and spatial constraints. If the resulting schedule misses the bound, the outer step is repeated with that information. This gives near-optimal schedules for large teams very quickly.

**How close to the paper.** Inspired by Tercio's decomposition, written from general knowledge of the method (the full paper was not machine-read). The outer step is a workload-balancing greedy assignment with penalties on the robot that finished last, not a mixed-integer program; the inner step is the bench's schedule builder with hop-order priorities.

**Parameters** (editable in the Run tab):

- `iterations` (int, default `15`, range 1 to 100)

**Papers.**

- M. C. Gombolay, R. J. Wilcox, J. A. Shah (2018). *Fast Scheduling of Robot Teams Performing Tasks With Temporospatial Constraints*. IEEE Transactions on Robotics 34(1). https://people.csail.mit.edu/gombolay/Publications/Gombolay_TRO_2018.pdf

Source: [`python/bench/mrta/tercio.py`](../python/bench/mrta/tercio.py)


### `meng_ga`: Improved GA for multi-AGV job shops (Meng et al.)

**In one line.** Genetic algorithm on the operation sequence; the transport robot for each job is chosen while decoding as the one that can reach it earliest; near-duplicate individuals are replaced to keep diversity.

**How it works.** The chromosome is an operation-sequence string (each product appears once per remaining hop, so the j-th appearance of P2 means P2's j-th transport). Decoding walks the string and gives each transport to the robot that can arrive at the pickup earliest. Crossover is POX (keep the positions of a random subset of products from one parent, fill the rest in the other parent's order), mutation swaps two genes, and every few generations a diversity check regenerates individuals that are near-copies of another with the same makespan. The paper reports new best-known results on 34 benchmark instances.

**How close to the paper.** Operation-sequence encoding, earliest-arrival robot decoding, POX crossover, swap mutation and the diversity check, as in the paper. The machine-selection string is left out because our products have fixed machines (no alternatives yet). Fitness is makespan. Defaults are smaller than the paper's (population 200, 200 generations) so it runs in the browser.

**Parameters** (editable in the Run tab):

- `population` (int, default `30`, range 6 to 200)
- `generations` (int, default `40`, range 1 to 500)
- `crossover` (float, default `0.8`, range 0.0 to 1.0)
- `mutation` (float, default `0.1`, range 0.0 to 1.0)
- `seed` (int, default `1`, range 0 to 99999)

**Papers.**

- L. Meng, W. Cheng, B. Zhang, W. Zou, W. Fang, P. Duan (2023). *An Improved Genetic Algorithm for Solving the Multi-AGV Flexible Job Shop Scheduling Problem*. Sensors 23(8). https://pmc.ncbi.nlm.nih.gov/articles/PMC10144946/

Source: [`python/bench/mrta/meng_ga.py`](../python/bench/mrta/meng_ga.py)


### `sun_ga`: Hybrid GA with conflict-free routing (Sun et al.)

**In one line.** A genetic algorithm decides which robot carries each job; collision-free routes are then found on a time-window map. Pair it with a collision-avoiding MAPF algorithm.

**How it works.** The paper integrates machine scheduling and AGV scheduling in a flexible job shop and adds conflict-free routing: a genetic algorithm searches the AGV assignment, and a time-window Dijkstra plans routes that avoid head-on and node conflicts while minimising waiting. Makespan is the objective. It was tested on 82 benchmark problems and a real lab job shop with three AGVs and four machines. In this bench the split is natural: this plug-in is the GA part and your MAPF choice (for example CBS, PBS or prioritized) is the routing part, with the bench's feedback loop passing route delays back into the schedule.

**How close to the paper.** Inspired by the paper: GA over the robot-assignment genes with a fixed hop-order job sequence, uniform crossover and reassignment mutation. The paper's exact GA operators were not in the part of the paper that could be read, and its time-window routing is replaced by the MAPF module.

**Parameters** (editable in the Run tab):

- `population` (int, default `24`, range 6 to 200)
- `generations` (int, default `30`, range 1 to 500)
- `mutation` (float, default `0.15`, range 0.0 to 1.0)
- `seed` (int, default `1`, range 0 to 99999)

**Papers.**

- J. Sun, Z. Xu, Z. Yan, L. Liu, Y. Zhang (2023). *An Approach to Integrated Scheduling of Flexible Job-Shop Considering Conflict-Free Routing Problems*. Sensors 23(9). https://www.mdpi.com/1424-8220/23/9/4526

Source: [`python/bench/mrta/sun_ga.py`](../python/bench/mrta/sun_ga.py)


## MAPF: multi-agent path finding

| id | name | one-line summary |
|---|---|---|
| `independent` | Independent A* (no avoidance) | Baseline: every robot takes its own shortest route; collisions are only reported, not avoided. |
| `prioritized` | Prioritized planning | Robots plan one after another; each avoids the (cell, time) slots already reserved by earlier robots. |
| `cbs` | Conflict-Based Search (CBS) | Plans every robot alone, finds the first collision, then branches: forbid the cell/time for one robot or the other. Finds minimum-total-time plans. |
| `eecbs` | EECBS-style bounded-suboptimal CBS | CBS that accepts plans up to w times the best cost, and among those first expands the node with the fewest collisions. Much faster than exact CBS. |
| `pbs` | PBS (priority-based search) | Searches over which robot gets priority when two collide, instead of over cells and times. Fast and simple. |
| `pibt` | PIBT (priority inheritance with backtracking) | Decides one time step at a time: robots pick their next cell in priority order, and a robot in the way is asked to move first. |
| `lacam` | LaCAM (lazy constraints addition search) | A search over whole-team positions in which PIBT proposes each next step; remembered positions stop it from going round in circles. |
| `lns2` | MAPF-LNS2 (repair by large neighbourhood search) | Makes a quick plan that may still collide, then repeatedly re-plans small groups of colliding robots until no collisions are left. |
| `rhcr` | RHCR (rolling-horizon windowed replanning) | Plans collision-free only for the next w steps, executes h of them, then replans from where the robots really are. Built for robots that keep getting new jobs. |
| `traffic_flow` | Traffic-flow guided PIBT | First gives every robot a guide route that avoids congested and head-on aisles, then lets PIBT follow those guide routes step by step. |
| `adg` | Robust execution with an Action Dependency Graph | Plans with a chosen solver, then executes the plan with random robot delays while keeping the plan's order at every cell, so delays never cause collisions. |

### `independent`: Independent A* (no avoidance)

**In one line.** Baseline: every robot takes its own shortest route; collisions are only reported, not avoided.

**How it works.** Every robot plans its own fastest route with space-time A* and ignores all other robots. Collisions are reported, not avoided. It is the baseline that shows how many conflicts the other algorithms have to resolve.

**How close to the paper.** Plain space-time A* per robot.

**Papers.**

- P. E. Hart, N. J. Nilsson, B. Raphael (1968). *A Formal Basis for the Heuristic Determination of Minimum Cost Paths (A*)*. IEEE Transactions on Systems Science and Cybernetics 4(2). https://doi.org/10.1109/TSSC.1968.300136

Source: [`python/bench/mapf/independent.py`](../python/bench/mapf/independent.py)


### `prioritized`: Prioritized planning

**In one line.** Robots plan one after another; each avoids the (cell, time) slots already reserved by earlier robots.

**How it works.** Robots are planned one after another in a priority order. Each robot uses space-time A* and avoids the (cell, time) slots already reserved by the robots planned before it (a reservation table). If some robot cannot find a route, other random orders are tried. Fast and usually good, but a fixed order can make a solvable problem look unsolvable.

**How close to the paper.** Cooperative A* with a reservation table and random restarts.

**Parameters** (editable in the Run tab):

- `order` (choice, default `by_release`, one of ['by_release', 'longest_first'])
- `restarts` (int, default `8`, range 0 to 50)
- `seed` (int, default `1`, range 0 to 99999)

**Papers.**

- M. Erdmann, T. Lozano-Pérez (1987). *On Multiple Moving Objects*. Algorithmica 2. https://lis.csail.mit.edu/pubs/tlp/multiple-moving.pdf
- D. Silver (2005). *Cooperative Pathfinding*. AIIDE 2005. https://ojs.aaai.org/index.php/AIIDE/article/view/18726

Source: [`python/bench/mapf/prioritized.py`](../python/bench/mapf/prioritized.py)


### `cbs`: Conflict-Based Search (CBS)

**In one line.** Plans every robot alone, finds the first collision, then branches: forbid the cell/time for one robot or the other. Finds minimum-total-time plans.

**How it works.** Conflict-Based Search plans every robot alone, then looks for the first collision. It branches into two children: in one, robot A may not be at that cell at that time; in the other, robot B may not. Each child re-plans only the constrained robot. Always expanding the cheapest node gives a plan with the minimum total time. Optimal but can be slow when many robots share aisles; here it falls back to prioritized planning after a node limit.

**How close to the paper.** Basic CBS (no bypassing, no cardinal-conflict prioritising); node limit and fallback are our additions.

**Parameters** (editable in the Run tab):

- `max_nodes` (int, default `1500`, range 10 to 20000)
- `fallback` (choice, default `yes`, one of ['yes', 'no'])

**Papers.**

- G. Sharon, R. Stern, A. Felner, N. R. Sturtevant (2015). *Conflict-Based Search for Optimal Multi-Agent Pathfinding*. Artificial Intelligence 219. https://people.engr.tamu.edu/guni/pistar/Papers/CBS-AIJ15.pdf

Source: [`python/bench/mapf/cbs.py`](../python/bench/mapf/cbs.py)


### `eecbs`: EECBS-style bounded-suboptimal CBS

**In one line.** CBS that accepts plans up to w times the best cost, and among those first expands the node with the fewest collisions. Much faster than exact CBS.

**How it works.** Conflict-Based Search keeps a tree of constraint sets and always expands the cheapest node, which is optimal but slow when there are many collisions. The bounded-suboptimal family (ECBS, EECBS) keeps a FOCAL list: every node whose cost is at most w x the cheapest known lower bound. From FOCAL it picks the node with the fewest collisions, because that node is probably closest to a collision-free plan. The result is guaranteed to cost at most w times the optimum. EECBS adds explicit estimation (an online-learned guess of each node's final cost) to choose between the cheapest node, the FOCAL node and the best-estimate node.

**How close to the paper.** Simplified: the high level uses FOCAL search with the w bound (the ECBS/EECBS core idea); the low level stays our optimal space-time A*, so the bound holds. The explicit-estimation part of EECBS and its extra speed-ups are not implemented.

**Parameters** (editable in the Run tab):

- `w` (float, default `1.2`, range 1.0 to 3.0)
- `max_nodes` (int, default `1500`, range 10 to 20000)
- `fallback` (choice, default `yes`, one of ['yes', 'no'])

**Papers.**

- J. Li, W. Ruml, S. Koenig (2021). *EECBS: A Bounded-Suboptimal Search for Multi-Agent Path Finding*. AAAI 2021. https://arxiv.org/pdf/2010.01367
- M. Barer, G. Sharon, R. Stern, A. Felner (2014). *Suboptimal Variants of the Conflict-Based Search Algorithm for the Multi-Agent Pathfinding Problem (ECBS)*. SoCS 2014. https://people.engr.tamu.edu/guni/pistar/Papers/SOCS14-BCBS.pdf

Source: [`python/bench/mapf/eecbs.py`](../python/bench/mapf/eecbs.py)


### `pbs`: PBS (priority-based search)

**In one line.** Searches over which robot gets priority when two collide, instead of over cells and times. Fast and simple.

**How it works.** Start with every robot planned on its own. Find the first collision between robots i and j and branch into two children: 'i has priority over j' and 'j has priority over i'. In a child, the lower-priority robot (and every robot below it) is re-planned so it avoids all robots above it. The search goes depth-first, always into the cheaper child, so it finds a good collision-free plan quickly. Unlike plain prioritized planning, the priority order is not fixed in advance: PBS discovers it.

**How close to the paper.** Follows the paper's depth-first search over pairwise priorities. The low level is our space-time A*; the node limit and the fallback to prioritized planning are our additions.

**Parameters** (editable in the Run tab):

- `max_nodes` (int, default `800`, range 10 to 20000)
- `fallback` (choice, default `yes`, one of ['yes', 'no'])

**Papers.**

- H. Ma, D. Harabor, P. J. Stuckey, J. Li, S. Koenig (2019). *Searching with Consistent Prioritization for Multi-Agent Path Finding*. AAAI 2019. https://arxiv.org/pdf/1812.06356

Source: [`python/bench/mapf/pbs.py`](../python/bench/mapf/pbs.py)


### `pibt`: PIBT (priority inheritance with backtracking)

**In one line.** Decides one time step at a time: robots pick their next cell in priority order, and a robot in the way is asked to move first.

**How it works.** Every time step each robot ranks its neighbouring cells by distance to its goal. The robot with the highest priority picks first; if the cell it wants is occupied, the robot sitting there inherits the priority and must move out of the way (recursively). If that robot cannot move, the first robot backtracks and tries its next cell. Priority grows while a robot has not reached its goal, so nobody waits forever on well-connected maps. Very fast (one pass per step) and reacts instantly to changes, but it does not look ahead, so on narrow dead-end corridors it can stall.

**How close to the paper.** Faithful to Algorithm 1 of the paper. Adapted to our model: a robot with k steps per cell may move only after standing still k-1 steps, and robots leave the map after their last delivery. If PIBT stalls within the time horizon it falls back to prioritized planning (switchable).

**Parameters** (editable in the Run tab):

- `fallback` (choice, default `yes`, one of ['yes', 'no'])
- `seed` (int, default `1`, range 0 to 99999)

**Papers.**

- K. Okumura, M. Machida, X. Défago, Y. Tamura (2019). *Priority Inheritance with Backtracking for Iterative Multi-agent Path Finding*. IJCAI 2019; journal version Artificial Intelligence 2022. https://arxiv.org/pdf/1901.11282v4

Source: [`python/bench/mapf/pibt.py`](../python/bench/mapf/pibt.py)


### `lacam`: LaCAM (lazy constraints addition search)

**In one line.** A search over whole-team positions in which PIBT proposes each next step; remembered positions stop it from going round in circles.

**How it works.** LaCAM searches in the space of configurations (where every robot is at one moment). It never lists all successors of a configuration, which would be impossible for many robots. Instead it asks PIBT for one successor. If that configuration was seen before, LaCAM goes back and lazily adds a constraint ('robot j must go to cell v') and asks PIBT again, so over time it tries every option. This makes it complete on finite maps (it finds a solution if one exists) while staying almost as fast as PIBT. It is the current state of the art for planning hundreds of robots quickly.

**How close to the paper.** Core LaCAM loop (depth-first high level, lazy low-level constraint tree, PIBT as the successor generator, re-insertion of revisited configurations). Adapted to legs with release times: the configuration key includes the time until the last release has passed. Not implemented: LaCAM* anytime refinement. A node limit and fallback to PIBT/prioritized keep it inside the time limit.

**Parameters** (editable in the Run tab):

- `max_nodes` (int, default `20000`, range 100 to 200000)
- `fallback` (choice, default `yes`, one of ['yes', 'no'])
- `seed` (int, default `1`, range 0 to 99999)

**Papers.**

- K. Okumura (2023). *LaCAM: Search-Based Algorithm for Quick Multi-Agent Pathfinding*. AAAI 2023. https://arxiv.org/pdf/2211.13432
- K. Okumura (2024). *Engineering LaCAM*: Towards Real-Time, Large-Scale, and Near-Optimal Multi-Agent Pathfinding*. AAMAS 2024. https://arxiv.org/pdf/2308.04292

Source: [`python/bench/mapf/lacam.py`](../python/bench/mapf/lacam.py)


### `lns2`: MAPF-LNS2 (repair by large neighbourhood search)

**In one line.** Makes a quick plan that may still collide, then repeatedly re-plans small groups of colliding robots until no collisions are left.

**How it works.** Step 1: plan robots one by one in a random order; a robot that cannot find a collision-free route takes its own shortest route anyway, so the plan may contain collisions. Step 2 (repair loop): pick a small group (a 'neighbourhood') of robots, remove their routes and re-plan them in a random order around everybody else. Keep the new routes if the number of colliding robot pairs did not go up. The group is chosen in one of three ways (robots in a collision cluster, robots that failed, or random robots), and the method learns which way works best on this map (adaptive LNS). It is one of the most practical ways to get a collision-free plan fast when many robots share narrow aisles.

**How close to the paper.** Follows the paper's loop (initial prioritized plan that tolerates collisions, adaptive choice of collision-based / failure-based / random neighbourhoods, accept if colliding pairs do not increase). Simplified: the paper's SIPPS low level minimises collisions; here a robot is re-planned with hard avoidance first and only takes its plain shortest route if that fails.

**Parameters** (editable in the Run tab):

- `neighbourhood` (int, default `4`, range 2 to 16)
- `iterations` (int, default `300`, range 1 to 5000)
- `fallback` (choice, default `yes`, one of ['yes', 'no'])
- `seed` (int, default `1`, range 0 to 99999)

**Papers.**

- J. Li, Z. Chen, D. Harabor, P. J. Stuckey, S. Koenig (2022). *MAPF-LNS2: Fast Repairing for Multi-Agent Path Finding via Large Neighborhood Search*. AAAI 2022. https://par.nsf.gov/servlets/purl/10350621

Source: [`python/bench/mapf/lns2.py`](../python/bench/mapf/lns2.py)


### `rhcr`: RHCR (rolling-horizon windowed replanning)

**In one line.** Plans collision-free only for the next w steps, executes h of them, then replans from where the robots really are. Built for robots that keep getting new jobs.

**How it works.** Rolling-Horizon Collision Resolution splits a long-running problem into short episodes. Every h time steps it takes the robots' current positions and their next jobs and calls a MAPF solver that only resolves collisions inside a window of w steps (w >= h); anything later is ignored for now. The robots execute h steps and the process repeats. Ignoring far-away collisions makes each episode cheap, and replanning often means new tasks, delays or blocked aisles are picked up quickly. The price is that it is incomplete: robots can occasionally get stuck, which the paper's authors note themselves.

**How close to the paper.** Follows the RHCR framework with windowed prioritized planning as the inner solver (the paper also tests windowed PBS and ECBS). Robots that cannot be planned in a window try other random orders; if every order fails the planner reports failure.

**Parameters** (editable in the Run tab):

- `window_w` (int, default `12`, range 2 to 200)
- `replan_every_h` (int, default `5`, range 1 to 200)
- `restarts` (int, default `8`, range 0 to 30)
- `seed` (int, default `1`, range 0 to 99999)

**Papers.**

- J. Li, A. Tinka, S. Kiesel, J. W. Durham, T. K. S. Kumar, S. Koenig (2021). *Lifelong Multi-Agent Path Finding in Large-Scale Warehouses*. AAAI 2021. https://idm-lab.org/bib/abstracts/papers/aaai21b.pdf

Source: [`python/bench/mapf/rhcr.py`](../python/bench/mapf/rhcr.py)


### `traffic_flow`: Traffic-flow guided PIBT

**In one line.** First gives every robot a guide route that avoids congested and head-on aisles, then lets PIBT follow those guide routes step by step.

**How it works.** Plain PIBT sends every robot along its own shortest route, so popular aisles jam and robots meet head-on. This method first plans a guide route for each robot on a cost map that counts traffic: an aisle already used in the opposite direction (contraflow) and cells many robots pass through become expensive. Routes are then refined by re-planning a few robots at a time. During execution PIBT ranks a robot's next cells by 'distance along its guide route' instead of straight distance, so robots spread over parallel aisles and flow in consistent directions.

**How close to the paper.** Follows the idea of the paper: congestion-aware guide paths (contraflow and vertex load costs), a refinement pass, and PIBT guided by distance-to-guide-path. Simplified: plain Dijkstra with weighted costs instead of the paper's FOCAL search, and guide paths are computed once per planning call instead of every time step.

**Parameters** (editable in the Run tab):

- `contraflow_cost` (float, default `2.0`, range 0.0 to 10.0)
- `vertex_cost` (float, default `0.5`, range 0.0 to 10.0)
- `refine_rounds` (int, default `2`, range 0 to 20)
- `fallback` (choice, default `yes`, one of ['yes', 'no'])
- `seed` (int, default `1`, range 0 to 99999)

**Papers.**

- Z. Chen, D. Harabor, J. Li, P. J. Stuckey (2024). *Traffic Flow Optimisation for Lifelong Multi-Agent Path Finding*. AAAI 2024. https://arxiv.org/pdf/2308.11234v4

Source: [`python/bench/mapf/traffic_flow.py`](../python/bench/mapf/traffic_flow.py)


### `adg`: Robust execution with an Action Dependency Graph

**In one line.** Plans with a chosen solver, then executes the plan with random robot delays while keeping the plan's order at every cell, so delays never cause collisions.

**How it works.** A MAPF plan assumes every robot moves exactly on time, which real robots do not. The Action Dependency Graph (ADG) keeps only what matters: each robot's own sequence of moves, and, for every cell, the order in which robots pass through it. During execution a robot may enter a cell only after every robot planned to use that cell before it has left. A late robot therefore makes the others wait instead of crashing into them. Here the bench plans with the solver you pick, then simulates execution in which each robot is randomly delayed with the given probability per step, and returns the paths the robots actually drove. Set the delay to 0 to see the original plan.

**How close to the paper.** Implements the ADG execution rule (type-1 edges: a robot's own order; type-2 edges: who passes a cell first) on our grid paths. The paper's overlapped replanning (commit cut) is not implemented; the bench's own replanning handles events instead.

**Parameters** (editable in the Run tab):

- `base_solver` (choice, default `prioritized`, one of ['prioritized', 'pbs', 'eecbs', 'lns2'])
- `delay_probability` (float, default `0.15`, range 0.0 to 0.9)
- `seed` (int, default `1`, range 0 to 99999)

**Papers.**

- W. Hönig, S. Kiesel, A. Tinka, J. W. Durham, N. Ayanian (2019). *Persistent and Robust Execution of MAPF Schedules in Warehouses*. IEEE Robotics and Automation Letters 4(2). https://act.usc.edu/publications/Hoenig_RAL2019.pdf

Source: [`python/bench/mapf/adg.py`](../python/bench/mapf/adg.py)
