# EVRP-Capacitated

Final project for the graduate course MO824A (Topics in Combinatorial Optimization) at UNICAMP. The project addresses a capacitated electric vehicle routing problem with time windows and recharging stations, solved with two approaches: a tabu search in Java and a mixed-integer programming model in Python with Gurobi.

## Problem

Each instance describes a depot, customer locations with demands and time windows, and recharging stations. The electric vehicles are identical and have a battery capacity, a load capacity, a fuel consumption rate, a recharging rate, and an average speed. Distances are Euclidean. The instance format is documented in [`instances/readme.txt`](instances/readme.txt).

## Repository structure

| Path | Contents |
| --- | --- |
| `tabusearch/` | Tabu search in Java. `src/tabusearch/` contains the abstract tabu search framework, `src/problems/ecvrp/` contains the problem definition, evaluator, and solvers (`TS_ECVRP`, `TS_EVRP_NEIGHBORHOOD`), and `src/solutions/` contains the route, solution, and recharge point representations. |
| `gurobi/` | Mixed-integer model in Python using `gurobipy`, with modules for reading instances (`instance.py`), building the graph (`graph.py`), solving (`solver.py`), and handling and plotting solutions (`solution.py`). `solutions.csv` records solver results, and `instances/` contains the instances used by the model. |
| `instances/` | Benchmark instances (derived from Solomon instances, with names such as `c101`, `r101`, and `rc108`) and a description of the instance format. |

## Languages and tools

- Java
- Python
- Gurobi (Python API)
