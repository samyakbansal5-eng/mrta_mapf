# 10. References

Every paper cited by a built-in algorithm, generated from the algorithms' `INFO["papers"]`. The right column shows which plug-ins use it (`module:id`). For a wider, annotated review (about 35 papers grouped by topic) see the project's literature review; the eight must-reads are Gerkey & Matarić 2004, Stern et al. 2019, Sharon et al. 2015 (CBS), Koenig et al. 2006 (SSI auctions), Bilge & Ulusoy 1995, Liu et al. 2019 (TA-Hybrid), Li et al. 2021 (RHCR) and Fragapane et al. 2021.

| Paper | Used by |
|---|---|
| A. Verma, A. Gautam, T. Duhan, V. S. Shekhawat, S. Mohan (2025). [HMR-ODTA: Online Diverse Task Allocation for a Team of Heterogeneous Mobile Robots](https://arxiv.org/pdf/2505.08419). arXiv preprint. | `mrta:hmr_odta` |
| B. P. Gerkey, M. J. Matarić (2004). [A Formal Analysis and Taxonomy of Task Allocation in Multi-Robot Systems](https://cse-robotics.engr.tamu.edu/dshell/cs689/papers/gerkey04formal.pdf). International Journal of Robotics Research 23(9). | `mrta:greedy` |
| D. Silver (2005). [Cooperative Pathfinding](https://ojs.aaai.org/index.php/AIIDE/article/view/18726). AIIDE 2005. | `mapf:prioritized` |
| E. Bischoff, F. Meyer, J. Inga, S. Hohmann (2020). [Multi-Robot Task Allocation and Scheduling Considering Cooperative Tasks and Precedence Constraints](https://arxiv.org/pdf/2005.03902). IEEE SMC 2020. | `mrta:bischoff` |
| E. Nunes, M. Gini (2015). [Multi-robot Auctions for Allocation of Tasks with Temporal Constraints](https://www-users.cs.umn.edu/~gini/papers/Nunes2015aaai.pdf). AAAI 2015. | `mrta:tessi` |
| F. Werner (2011). [Genetic Algorithms for Shop Scheduling Problems: A Survey](https://wasd.urz.uni-magdeburg.de/werner/preprints/p11-31.pdf). Preprint, Otto-von-Guericke-Universität Magdeburg. | `mrta:genetic` |
| G. Sharon, R. Stern, A. Felner, N. R. Sturtevant (2015). [Conflict-Based Search for Optimal Multi-Agent Pathfinding](https://people.engr.tamu.edu/guni/pistar/Papers/CBS-AIJ15.pdf). Artificial Intelligence 219. | `mapf:cbs` |
| H. Ma, D. Harabor, P. J. Stuckey, J. Li, S. Koenig (2019). [Searching with Consistent Prioritization for Multi-Agent Path Finding](https://arxiv.org/pdf/1812.06356). AAAI 2019. | `mapf:pbs` |
| J. Hurink, S. Knust (2005). [Tabu Search Algorithms for Job-Shop Problems with a Single Transport Robot](https://research.utwente.nl/files/5112851/1579.pdf). European Journal of Operational Research 162(1). | `mrta:tabu` |
| J. Li, A. Tinka, S. Kiesel, J. W. Durham, T. K. S. Kumar, S. Koenig (2021). [Lifelong Multi-Agent Path Finding in Large-Scale Warehouses](https://idm-lab.org/bib/abstracts/papers/aaai21b.pdf). AAAI 2021. | `mapf:rhcr` |
| J. Li, W. Ruml, S. Koenig (2021). [EECBS: A Bounded-Suboptimal Search for Multi-Agent Path Finding](https://arxiv.org/pdf/2010.01367). AAAI 2021. | `mapf:eecbs` |
| J. Li, Z. Chen, D. Harabor, P. J. Stuckey, S. Koenig (2022). [MAPF-LNS2: Fast Repairing for Multi-Agent Path Finding via Large Neighborhood Search](https://par.nsf.gov/servlets/purl/10350621). AAAI 2022. | `mapf:lns2` |
| J. Sun, Z. Xu, Z. Yan, L. Liu, Y. Zhang (2023). [An Approach to Integrated Scheduling of Flexible Job-Shop Considering Conflict-Free Routing Problems](https://www.mdpi.com/1424-8220/23/9/4526). Sensors 23(9). | `mrta:sun_ga` |
| K. Okumura (2023). [LaCAM: Search-Based Algorithm for Quick Multi-Agent Pathfinding](https://arxiv.org/pdf/2211.13432). AAAI 2023. | `mapf:lacam` |
| K. Okumura (2024). [Engineering LaCAM*: Towards Real-Time, Large-Scale, and Near-Optimal Multi-Agent Pathfinding](https://arxiv.org/pdf/2308.04292). AAMAS 2024. | `mapf:lacam` |
| K. Okumura, M. Machida, X. Défago, Y. Tamura (2019). [Priority Inheritance with Backtracking for Iterative Multi-agent Path Finding](https://arxiv.org/pdf/1901.11282v4). IJCAI 2019; journal version Artificial Intelligence 2022. | `mapf:pibt` |
| L. Meng, W. Cheng, B. Zhang, W. Zou, W. Fang, P. Duan (2023). [An Improved Genetic Algorithm for Solving the Multi-AGV Flexible Job Shop Scheduling Problem](https://pmc.ncbi.nlm.nih.gov/articles/PMC10144946/). Sensors 23(8). | `mrta:meng_ga` |
| M. B. Dias, R. Zlot, N. Kalra, A. Stentz (2006). [Market-Based Multirobot Coordination: A Survey and Analysis](https://publications.ri.cmu.edu/storage/publications/pub_files/2006/7/01677943-1.pdf). Proceedings of the IEEE 94(7). | `mrta:auction` |
| M. Barer, G. Sharon, R. Stern, A. Felner (2014). [Suboptimal Variants of the Conflict-Based Search Algorithm for the Multi-Agent Pathfinding Problem (ECBS)](https://people.engr.tamu.edu/guni/pistar/Papers/SOCS14-BCBS.pdf). SoCS 2014. | `mapf:eecbs` |
| M. C. Gombolay, R. J. Wilcox, J. A. Shah (2018). [Fast Scheduling of Robot Teams Performing Tasks With Temporospatial Constraints](https://people.csail.mit.edu/gombolay/Publications/Gombolay_TRO_2018.pdf). IEEE Transactions on Robotics 34(1). | `mrta:tercio` |
| M. Erdmann, T. Lozano-Pérez (1987). [On Multiple Moving Objects](https://lis.csail.mit.edu/pubs/tlp/multiple-moving.pdf). Algorithmica 2. | `mapf:prioritized` |
| M. Liu, H. Ma, J. Li, S. Koenig (2019). [Task and Path Planning for Multi-Agent Pickup and Delivery](https://idm-lab.org/bib/abstracts/papers/aamas19a.pdf). AAMAS 2019. | `mrta:ta_hybrid` |
| P. E. Hart, N. J. Nilsson, B. Raphael (1968). [A Formal Basis for the Heuristic Determination of Minimum Cost Paths (A*)](https://doi.org/10.1109/TSSC.1968.300136). IEEE Transactions on Systems Science and Cybernetics 4(2). | `mapf:independent` |
| S. Koenig et al. (2006). [The Power of Sequential Single-Item Auctions for Agent Coordination](https://cdn.aaai.org/AAAI/2006/AAAI06-266.pdf). AAAI 2006. | `mrta:auction`, `mrta:tessi` |
| V. C. Kalempa, L. Piardi, M. Limeira, A. S. de Oliveira (2021). [Multi-Robot Preemptive Task Scheduling with Fault Recovery: A Novel Approach to Automatic Logistics of Smart Factories](https://pmc.ncbi.nlm.nih.gov/articles/PMC8512959). Sensors 21(19). | `mrta:kalempa` |
| W. Hönig, S. Kiesel, A. Tinka, J. W. Durham, N. Ayanian (2019). [Persistent and Robust Execution of MAPF Schedules in Warehouses](https://act.usc.edu/publications/Hoenig_RAL2019.pdf). IEEE Robotics and Automation Letters 4(2). | `mapf:adg` |
| Z. Chen, D. Harabor, J. Li, P. J. Stuckey (2024). [Traffic Flow Optimisation for Lifelong Multi-Agent Path Finding](https://arxiv.org/pdf/2308.11234v4). AAAI 2024. | `mapf:traffic_flow` |
| Z. Chen, J. Alonso-Mora, X. Bai, D. D. Harabor, P. J. Stuckey (2021). [Integrated Task Assignment and Path Planning for Capacitated Multi-Agent Pickup and Delivery](https://arxiv.org/pdf/2110.14891). IEEE Robotics and Automation Letters 6(3). | `mrta:rmca` |
| Á. Calvo, J. Capitán (2025). [Heterogeneous Multi-robot Task Allocation for Long-Endurance Missions in Dynamic Scenarios](https://arxiv.org/pdf/2411.02062). IEEE Transactions on Robotics 41 (arXiv 2024). | `mrta:calvo` |

## Further reading (not tied to one plug-in)

* R. Stern et al. (2019). *Multi-Agent Pathfinding: Definitions, Variants, and Benchmarks*. SoCS 2019. The standard definitions of MAPF conflicts used in this bench. https://arxiv.org/abs/1906.08291
* G. Fragapane, R. de Koster, F. Sgarbossa, J. O. Strandhagen (2021). *Planning and control of autonomous mobile robots for intralogistics: Literature review and research agenda*. European Journal of Operational Research 294(2). https://repub.eur.nl/pub/134773
* Ü. Bilge, G. Ulusoy (1995). *A Time Window Approach to Simultaneous Scheduling of Machines and Material Handling System in an FMS*. Operations Research 43(6). https://pubsonline.informs.org/doi/fpi/10.1287/opre.43.6.1058
* Pyodide project. https://pyodide.org
