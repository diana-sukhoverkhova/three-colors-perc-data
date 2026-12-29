# Three-color percolation on the honeycomb lattice

Monte Carlo data for *Colored percolation on the honeycomb lattice: the three-color case*.
The two datasets estimate the probability $R(p,L)$ that an open path crosses a finite lattice from left to right.

| Dataset | One row represents | CSV files | Data rows |
| --- | --- | ---: | ---: |
| [Sequential filling](results/4680545/) | One trajectory over the full range of $p$ | 70 | 350,000 |
| [Independent configurations](bfs_results/4696973/) | One configuration at fixed $p$ and $L$ | 41 | 14,350,000 |

Both datasets use $L = 32, 64, 128, 256, 512$. The 111 comma-separated files occupy about 731 MiB in total. Each file starts with a header row.

## Model and crossing event

The lattice contains $L \times L$ unit cells with two sites per cell, giving $N = 2L^2$ sites and open boundaries.
Site $B_{i,j}$ is adjacent to $A_{i,j}$, $A_{i+1,j}$ and $A_{i,j+1}$ whenever both indices are between $0$ and $L-1$.

Each site is independently occupied with probability $p$. Each occupied site independently takes one of three colors with equal probability.
An edge is open when both endpoints are occupied and have different colors.
A configuration spans the lattice if an open path connects any $A_{0,j}$ to any $B_{L-1,j'}$.

## Sequential filling

[`results/4680545/`](results/4680545/) contains `trials_0.csv` through `trials_69.csv`.
Each file contains 1,000 trajectories per size, for a total of 70,000 trajectories per size.
Each site receives a color and an independent uniform mark on $[0,1]$. Sites are added in increasing order of their marks. A union–find structure tracks the connected components.

| Column | Meaning |
| --- | --- |
| `L` | Linear size in unit cells |
| `seed` | Random seed for the batch. Each size uses a separate random stream. |
| `trial` | Trajectory number within a batch and size, starting at 1 |
| `k_jump` | First step at which the largest cluster has its greatest single-step increase |
| `jump` | Number of sites gained by the largest cluster at that step |
| `k_cross` | First step at which a left-to-right crossing exists |
| `p_cross` | Uniform mark of the site added at `k_cross` |
| `k_second` | First step at which the second-largest cluster reaches its maximum size |
| `second` | Maximum size of the second-largest cluster over the trajectory, in sites |

Each step adds one site, so `k_cross / (2 * L**2)` is the realized occupied fraction at first crossing. Use `p_cross` to estimate $R(p,L)$ at a prescribed occupation probability.

**Keep rows with empty `k_cross` and `p_cross`.** They represent trajectories that never span, even at $p=1$. Count a trajectory as spanning at $p$ if its `p_cross` is present and at most $p$. Divide by **all** trajectories at that size. For example, $R(1,32)$ is estimated by $49{,}440 / 70{,}000$.

## Independent configurations

[`bfs_results/4696973/`](bfs_results/4696973/) contains `bfs_0.csv` through `bfs_40.csv`.
File `bfs_i.csv` corresponds to $p = 0.97500 + 0.00050 i$ for $i = 0, \ldots, 40$.
Each file contains 70,000 independent configurations per size. Clusters are identified by breadth-first search (BFS).

| Column | Meaning |
| --- | --- |
| `L` | Linear size in unit cells |
| `p` | Site occupation probability |
| `seed` | Base random seed. Each pair of size and occupation probability uses a separate random stream. |
| `trial` | Configuration number within a pair, starting at 1 |
| `occupied` | Number of occupied sites |
| `span` | 1 if a left-to-right crossing exists, 0 otherwise |
| `s1` | Size of the largest cluster, in sites |
| `s2` | Size of the second-largest cluster, in sites, or 0 if absent |
| `sum_sq_rest` | Sum of squared cluster sizes after excluding one largest cluster |

At fixed $p$ and $L$, the mean of `span` estimates $R(p,L)$. Divide `s1` and `s2` by $2L^2$ to obtain fractions of all lattice sites. Tied clusters are counted separately.

## Example: compare the two crossing probabilities

Run this Python 3 example from the repository root. It uses only the standard library and reads one row at a time.
For $L=128$ and $p=0.98300$, the independent configurations are in [`bfs_16.csv`](bfs_results/4696973/bfs_16.csv).

```python
import csv
from pathlib import Path

L, p = 128, 0.983


def rows(files):
    for path in files:
        with path.open(newline="") as stream:
            for row in csv.DictReader(stream):
                if int(row["L"]) == L:
                    yield row


trials = Path("results/4680545").glob("trials_*.csv")
hits = total = 0
for row in rows(trials):
    total += 1
    mark = row["p_cross"]
    if mark and float(mark) <= p:
        hits += 1
print(f"Sequential filling: {hits}/{total} = {hits / total:.5f}")

bfs = Path("bfs_results/4696973/bfs_16.csv")
hits = total = 0
for row in rows([bfs]):
    assert float(row["p"]) == p
    total += 1
    hits += int(row["span"])
print(f"BFS: {hits}/{total} = {hits / total:.5f}")
```

**Expected output**

```text
Sequential filling: 34774/70000 = 0.49677
BFS: 34762/70000 = 0.49660
```

The two samples are independent. Within the sequential dataset, estimates at different values of $p$ share the same trajectories. When bootstrapping a crossing curve, resample entire trajectories within each size. For BFS, resample configurations separately for each pair of $p$ and $L$.
