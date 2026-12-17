# Factory Bench documentation

Start with the overview if you are new to the project. Each page explains its topic from the basics.

| # | Page | What it covers |
|---|---|---|
| 1 | [Overview](01-overview.md) | The factory problem, MRTA vs MAPF, glossary, what is confirmed and what is assumed |
| 2 | [Architecture](02-architecture.md) | How the pieces fit: Python engine, browser worker, web app, feedback loop, events |
| 3 | [Shared interface](03-shared-interface.md) | The exact data passed between MRTA and MAPF (tasks, assignment, schedule, legs, paths, feedback, state) |
| 4 | [Algorithms](04-algorithms.md) | All 14 MRTA and 11 MAPF algorithms: how each works, its parameters, papers and how close it is to the paper, plus sample results |
| 5 | [Scenarios](05-scenarios.md) | The factory JSON format, events, validation rules, ASCII maps, the sample factories |
| 6 | [Running and deploying](06-running-and-deploying.md) | Run locally, environment variables, deploy on Vercel |
| 7 | [Testing](07-testing.md) | Test layers, what "valid" means, reproducing the comparison tables |
| 8 | [Writing your own algorithm](08-writing-your-own-algorithm.md) | Plug-in templates for MRTA and MAPF |
| 9 | [Limitations and future work](09-limitations-and-future-work.md) | Honest list of what is simplified or missing, and next steps |
| 10 | [References](10-references.md) | Every paper behind the built-in algorithms |
| | [Contributions](CONTRIBUTIONS.md) | Who owns which part of the project |
