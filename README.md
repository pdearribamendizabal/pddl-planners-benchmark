# Which AI planner should you use? A benchmark

![PDDL](https://img.shields.io/badge/PDDL-4B5563?style=flat-square)

A comparison of three classical planners, **LAMA-first**, **Dual-BFWS** and **Metric-FF**, on problems of growing size: planetary rovers and warehouse logistics. 18 runs measuring coverage, plan length, search effort and time.

**[Read the paper](paper_es.pdf)** (6 pages, journal format, Spanish)

## Findings

![Plan length for each planner and problem](docs/plan_length.png)

- **LAMA-first** expanded the fewest nodes and found the shortest plans in Depots.
- **Metric-FF** found the shortest plans in Rovers.
- **Dual-BFWS** was the only one to solve the largest Depots problem before the server's 30-second limit, though its plans were up to 81 % longer.

> **Recommendation:** use LAMA-first by default and switch to Dual-BFWS when it runs out of time.

## Why the difference

Heuristic planners stall on plateaus, where many states look equally good. Dual-BFWS also rewards *novelty*, so it keeps moving. The cost is far more search, as the logarithmic scale shows.

<p align="center"><img src="docs/search_effort.png" alt="Nodes explored and search time for each planner" width="640"></p>

## Contents

| Path | What it holds |
|---|---|
| [`paper_es.pdf`](paper_es.pdf) | Full paper |
| [`pddl/`](pddl) | Domains and problems |
| [`results/summary.csv`](results/summary.csv) | One row per run |
| [`results/logs/`](results/logs) | Raw planner output |

To repeat a run, open a domain and a problem in [editor.planning.domains](https://editor.planning.domains) or in VS Code with the PDDL extension.

## Limitations

One run per case, on a shared online server whose time limit I could not control.

## Credits

Domains and problems come unmodified from [potassco/pddl-instances](https://github.com/potassco/pddl-instances) (International Planning Competition). Individual project for the Automated Reasoning and Planning course, Master's in Artificial Intelligence (UNIR), 2026. The use of AI assistance is stated in the paper.

---

**Pablo de Arriba Mendizábal** · [LinkedIn](https://www.linkedin.com/in/pdearribamendizabal) · [More projects](https://github.com/pdearribamendizabal)
