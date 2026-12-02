# CSE 220 Lab 4: Prefetching Championship

A data-prefetcher design for the [Scarab](https://github.com/litz-lab/scarab) simulator, evaluated on the
SPEC CPU2017 Top-3 SimPoint suite with the `golden_cove` configuration as the baseline.

**Result:** **+11.06%** geometric-mean speedup over golden_cove across all 20 workloads
(59 weighted simpoints), with no workload slower than the baseline, using **254,955 B** of
prefetcher metadata (limit: 256 KB = 262,144 B).

## Final design

| Level | Prefetchers |
|---|---|
| DCACHE | Stream prefetcher (with its own settings, independent of the LLC's), improved PC-stride prefetcher, Markov (correlation) prefetcher, spatial footprint prefetcher |
| DCACHE (all prefetches) | Perceptron prefetch filter, enforced only while the DCACHE miss rate is high |
| MLC | Markov prefetcher |
| LLC | golden_cove's own stream prefetcher, unchanged |

- **PC-stride:** three bug fixes (negative strides, repeated accesses to the same line, no notification on prefetch hits), adaptive per-load distance, per-load accuracy throttle, and fractional strides (strides that aren't whole cache lines).
- **Stream (DCACHE only):** starts after 2 accesses, tracks 32 streams, prefetches 4 lines at a time.
- **Markov:** training fixes, chaining 4 steps ahead with 2 successors per step, hashed set index, and compact 45-bit entries (12-bit partial tags, 30-bit successor offsets).
- **Spatial footprint (SMS-style):** 1 KB regions; patterns keyed by the triggering load and offset, used only after they repeat; plus a Bingo-style table of patterns for exact trigger addresses.
- **Perceptron filter:** six features, 5-bit weights, trained on hits, unused evictions, and wrongly rejected lines; enforced only while DCACHE misses are at least 50 per 1,000 accesses.

See [`results/progression.md`](results/progression.md) for how each step contributed, and
[`results/`](results/) for the final DCACHE and MLC tables.

## Repository layout

| Path | Contents |
|---|---|
| `patches/0001-…0016-*.patch` | The 16 changes to Scarab's prefetchers, in order, against Scarab commit `63fc7eb` |
| `patches/0017-*.patch` | Adds `lab4exp.json` to the Scarab repository |
| `patches/combined.diff` | All 17 patches as a single diff |
| `lab4exp.json` | scarab-infra experiment that reproduces the results: baseline, final design (`bg_l2048`), and backup (`a128_nofilt_dc12800`). Same file that patch 0017 adds |
| `results/` | Final DCACHE and MLC tables (CSV) and the design progression |

Every feature in the patches is **off by default**: with no extra settings, the patched Scarab behaves like stock Scarab.
The same commits are also available as a branch: [`woosebastian/scarab`, branch `lab4_pref`](https://github.com/woosebastian/scarab/tree/lab4_pref).

## Reproducing

`lab4exp.json` names each configuration's Scarab binary by commit hash:

| Config | Binary | Code |
|---|---|---|
| `baseline` | `scarab_63fc7eb` | Unmodified Scarab |
| `bg_l2048` | `scarab_a142553` | Final design (patches 0001–0016) |
| `a128_nofilt_dc12800` | `scarab_bbfdd16` | Backup without the filter (patches 0001–0015; the filter is turned off by its settings) |

**Option A: use the branch.** The hashes above exist there, so `lab4exp.json` works as is:

```bash
git clone -b lab4_pref https://github.com/woosebastian/scarab.git ~/scarab
cp ~/scarab/lab4exp.json ~/scarab-infra/json/
cd ~/scarab-infra && ./sci --sim lab4exp
```

**Option B: apply the patches.** Applying them creates commits with different hashes, so point
`lab4exp.json` at your own commits afterwards:

```bash
git clone https://github.com/litz-lab/scarab.git ~/scarab
cd ~/scarab
git checkout -b lab4_pref 63fc7eb
git am /path/to/this/repo/patches/00*.patch
FINAL=$(git rev-parse --short HEAD~1)
BACKUP=$(git log --format=%h -1 --grep="spatial footprint prefetcher (SMS-style)")
sed -i "s/scarab_a142553/scarab_$FINAL/; s/scarab_bbfdd16/scarab_$BACKUP/" lab4exp.json
cp lab4exp.json ~/scarab-infra/json/
cd ~/scarab-infra && ./sci --sim lab4exp
```

scarab-infra builds each binary automatically from the commit it names. The paths in `lab4exp.json`
use `/home/$USER/...`, matching scarab-infra's defaults; adjust them if your setup differs.

The tables in `results/` were computed from Scarab's statistics for each simpoint, combined using
the simpoint weights in scarab-infra's `workloads_top_simp.json`:

| Metric | Definition |
|---|---|
| IPC | `NODE_INST_COUNT / NODE_CYCLE` |
| Speedup | IPC ÷ baseline IPC; the geomean row is the geometric mean over all 20 workloads |
| Misses (MPKI) | Demand misses per 1,000 instructions (`DCACHE_MISS` or `MLC_MISS`) |
| Coverage | used prefetches ÷ (used prefetches + demand misses) |
| Accuracy | used prefetches ÷ (used + unused prefetches) |
| Timeliness | used prefetches ÷ (used prefetches + late prefetches) |

Used, unused, and late prefetches come from `PREF_DCACHE_TOTAL_USED`, `PREF_DCACHE_TOTAL_NOT_USED`,
and `DCACHE_PREF_LATE` at the DCACHE, and `PREF_MLC_TOTAL_USED`, `CORE_EVICTED_MLC_PREF_NOT_USED`,
and `MLC_PREF_LATE` at the MLC. A "-" means the workload issued no prefetches at that level.

## Storage

| Component | Size |
|---|---|
| DCACHE Markov (9,216 sets × 2 successors × 45 bits) | 103,680 B |
| MLC Markov (4,096 sets × 4 successors × 45 bits) | 92,160 B |
| Spatial footprint prefetcher (128 active regions; 1,024 × 2 per-load and 2,048 × 2 per-address pattern tables) | 25,040 B |
| Perceptron filter (weights, pending- and rejected-prefetch records) | 17,568 B |
| PC-stride table (256 entries) | 13,120 B |
| DCACHE stream (32 buffers) | 1,828 B |
| Prefetch queues (32 + 64 entries at 16 B) | 1,536 B |
| Last-miss registers and gate counters | 23 B |
| **Total** | **254,955 B** |

Assumptions: 48-bit virtual addresses (42-bit line addresses), partial tags where the design uses them,
Markov replacement order kept by position within each set. Counting explicit LRU bits as well gives
258,683 B, still under the limit. golden_cove's own LLC prefetcher is part of the baseline and isn't counted.

## Notes on the rules

- All prefetchers train at the DCACHE or MLC and prefetch into the DCACHE or MLC; golden_cove's LLC prefetcher keeps its default behavior.
- All prefetches are queued through Scarab's prefetch framework, which issues them with `new_mem_req`. Every table is bounded and learns online from past accesses only.
- **Disclosure:** the perceptron filter (`pref_ppf.c`) is implemented inside the prefetch framework (`pref_common.c`) rather than as a standalone prefetcher. It affects only DCACHE-bound prefetches and changes no cache, memory, or core code. A configuration without it (`a128_nofilt_dc12800`, included in `lab4exp.json`) reaches **+10.80%**.

## What didn't work

- **Indirect (IMP-style) prefetching:** not possible, because the traces contain addresses but no loaded values.
- **Fixed long prefetch distances:** they hurt, because gcc_r_3 is bandwidth-bound; adaptive distance replaced them.
- **Far-ahead MLC prefetching and an MLC stream prefetcher:** little gain, since the remaining MLC misses are irregular.
- **A larger DCACHE prefetch queue:** it hurt, because the 32-entry queue acts as a throttle and drops prefetches when memory is busy.
- **An always-on prefetch filter:** −0.44 points; filtering only pays off under memory pressure.
- **Spatial prefetches into the MLC instead of the DCACHE:** about −1.9 points.
- **More aggressive settings (deeper MLC chains, longer stream distance):** they help mcf_r but hurt gcc_r_3 and xalancbmk_r, and no signal tried could tell those workloads apart.

## License

The patches modify Scarab, which is distributed under its own license; see the Scarab repository.
