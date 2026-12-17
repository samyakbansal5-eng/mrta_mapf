# 9. Limitations and future work

## Known limitations (honest list)

**Model of the factory**

* Time is discrete (whole time steps) and the floor is a grid; real robots move continuously and accelerate.
* A robot carries one product at a time; a machine processes one product at a time (capacity 1).
* Not modelled at all yet: due dates/deadlines, release times of orders, quantities (batches), alternative machines for the same operation, robot battery and charging, cooperative tasks needing two robots.
* `machines.type` is stored and shown but no algorithm uses it; robot "types" exist only through `payload`, `step_cost` and `can_carry`.
* A failed robot stays on its cell as an obstacle. If it fails in the only aisle to a station, MAPF cannot reach that station and the run fails with a clear message (for example, R1 failing at t=10 in `small_factory`).
* The sample factories use made-up numbers.

**Algorithms**

* Several paper algorithms are simplified ("inspired" or "core loop"); each one's `fidelity` text in [Algorithms](04-algorithms.md) says what was left out.
* Exact CBS stops after a node limit and falls back to prioritized planning on busy maps; the result is then valid but not proven optimal, and the run shows a "FELL BACK" warning.
* PIBT-family planners (PIBT, LaCAM, RHCR, traffic-flow) can stall in narrow dead-end corridors; they then fall back to prioritized planning.
* Prioritized planning and RHCR are incomplete: they can fail on problems that do have a solution.
* The MRTA ↔ MAPF loop is a heuristic: it stops after a fixed number of rounds and does not prove the combined plan is optimal.

**App**

* Everything runs in the visitor's browser (Pyodide); large maps or slow algorithms (CBS, tabu, GAs with big populations) can take seconds there.
* Plans saved in the Plan editor live in the browser's local storage only.
* The Claude import converter has not yet been tested with a real API key.

## Not decided yet (needs the professor)

* The official project titles and the exact evaluation metrics.
* The meaning of "Direct 10 20 / Indirect 100 1000" in the handwritten notes.
* Real factory data (layout, machine times, fleet) to replace the samples.

## Future work

Ordered roughly from small to large:

1. **Use machine types:** let a product step say "any CNC machine" and let MRTA choose the machine (flexible job shop).
2. **Deadlines and release times** in the scenario format, so TeSSI, HMR-ODTA and Calvo can use their full objectives (lateness, tardiness).
3. **Battery and charging stations** as a robot property and a task type.
4. **Continuous-time MAPF (CCBS)** and robots that occupy more than one cell.
5. **Lifelong operation:** orders arriving during the run instead of a fixed product list (RHCR and the auctions are already built for this).
6. **Learning-based schedulers** (e.g. graph neural networks or reinforcement learning) as plug-ins, compared against the classical ones on the same bench.
7. **Real data and a real robot test:** replace the sample numbers with a measured layout, and replay a plan on small physical or simulated robots (ROS 2 / Gazebo).
8. **Benchmark suite:** standard MAPF maps (Stern et al. 2019) and job-shop instances (Bilge & Ulusoy 1995 layouts), with results exported as CSV for the report.
