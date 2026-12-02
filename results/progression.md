# Progression of the design

Geometric-mean speedup over the golden_cove baseline across all 20 workloads (59 weighted simpoints).

| Step | Config | Geomean |
|---|---|---|
| Scarab's stock PC-stride prefetcher at the DCACHE | `dc_stridepc` | +3.22% |
| Three bug fixes to the PC-stride prefetcher | `spc_fixed` | +3.71% |
| + DCACHE stream prefetcher | `dc_stream_spc` | +4.99% |
| + adaptive distance and accuracy throttle (worst workload −1.75% → −0.54%) | `dss_adapt64_acc` | +4.98% |
| + fractional strides, Markov prefetcher at the DCACHE and MLC | `frac_mkvboth_4k2` | +6.12% |
| Separate Markov table sizes per level | `frac_mkv_dc4k2_mlc4k4_spc512` | +6.52% |
| Markov training fixes + chaining (depth 4, width 2) | `mkvfix_d4_w2` | +7.25% |
| Hashed Markov set index | `best_hash` | +7.29% |
| DCACHE-only stream settings (32 streams, train after 2, degree 4) | `st_b32_t2_n4` | +8.81% |
| Compact Markov entries (12-bit tags, 30-bit successor offsets) | `cmp_dc13k_spc256` | +9.31% |
| Pressure-gated perceptron prefetch filter | `gate80_tm16` | +9.38% |
| Spatial footprint prefetcher (1 KB regions) | `sms_r16` | +10.86% |
| Larger spatial-prefetcher tables, filter gate at 50 | `a128_g50` | +11.03% |
| Per-address pattern table (final) | `bg_l2048` | **+11.06%** |
