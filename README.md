# The Quest for a Treasure

I compared five search algorithms on a grid with different terrain types and obstacles. Each run used the same start and goal so I could compare path quality and the resources each algorithm used.

## Results from the reported grid

| Algorithm | Path cost | Nodes expanded | Runtime (s) | Memory (KB) |
| --- | ---: | ---: | ---: | ---: |
| Breadth-first search | 18 | 97 | 0.0047 | 12.95 |
| Depth-first search | 36 | 133 | 0.0068 | 12.01 |
| Uniform-cost search | 18 | 91 | 0.0039 | 11.76 |
| Greedy best-first search | 18 | 19 | 0.0080 | 3.30 |
| A* | 18 | 82 | 0.0035 | 11.85 |

A* matched uniform-cost search on path cost and expanded nine fewer nodes. Greedy best-first search expanded the fewest nodes on this grid and had the highest reported runtime. These figures describe the reported grid and test run.
