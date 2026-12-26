# Newton solves on DISV grids and PEST++ IES

26 December 2026 · [Changelog](../CHANGELOG.md) · [Build](BUILD.md) · [IES setup](IES.md)

## Running the solver

1. Install the updated source in a clean folder or run `Start.cmd` after updating the source. Setup checks for `register_newton_assembly` and rebuilds the patched MODFLOW 6.8.2 DLL if necessary. Manual installations must rerun [the native build](BUILD.md). Keep the stock CPU executable separate.
2. Use `Start.cmd` for the standard setup. For eligible DISV Newton systems the CUDA solver can reuse the multigrid hierarchy within a realization and replay the V-cycle via CUDA Graphs. BiCGSTAB still checks convergence.
3. To try the **experimental** CUDA assembly path, use `Start-Newton-CUDA.cmd` and select NVIDIA. Only supported NPF and STO contributions and Newton derivatives are offloaded. MODFLOW still handles boundary packages and updates the matrix between stages. Unsupported cases may retain CPU assembly. Check the recorded call counts and any fallback in `cuda.json` under `assembly.newton`.
4. To reuse memory across realizations, also enable **Reuse CUDA context between runs** in PEST++ IES. This option is experimental and off by default. The serial worker checks grid connectivity and matrix slots, reuses compatible GPU buffers and the compiled kernel, and reloads hydraulic properties and state. CUDA graph capture uses one stream per thread and device. Inspect `gpu/evaluations.jsonl` for `mesh_reused`, `buffers_reused` and `kernel_reused` under `newton_assembly`.

For controlled tests, set the following environment variables before launching `Start.cmd` from the same command prompt.

| Variable | Effect |
| --- | --- |
| `MF6_NEWTON_ASSEMBLY=1` | Enable experimental CUDA assembly. The Newton shortcut sets this flag. |
| `MF6_AUDIT_NEWTON=1` | Compare every offloaded assembly with native MODFLOW. Use `Start.cmd` with both flags for this audit. The Newton shortcut selects periodic checks. |
| `MF6_IES_NEWTON_CACHE=0` | Disable assembly workspace reuse in the persistent worker. |
| `MF6_NEWTON_REUSE=0`, `MF6_NEWTON_GRAPH=0` | Disable hierarchy reuse and graph capture respectively. |

The forward dialog now estimates VRAM before launch. The estimate is advisory. Drivers, other applications, solver choices and shared memory affect actual use.

**Experimental AMD Radeon support** requires a Windows OpenCL driver with FP64 (`cl_khr_fp64`). Select Radeon in the main window for IES or in the forward dialog. The default OpenCL solver uses GPU PCG for eligible systems and CPU BiCGSTAB with GPU matrix-vector products for nonsymmetric systems. MODFLOW assembles the matrix on CPU. CUDA workspace reuse, batching and automatic tuning do not apply to OpenCL. The standard installer still includes the CUDA dependencies.

## Measurements and limitations

### One large forward simulation

A five-layer DISV case had 609,819 active cells, 46 stress periods and 189 time steps over 365 days. The three CUDA runs used the same inputs and a linear tolerance of 10⁻⁷. Timings come from the development builds used for each optimization. The model is separate from the [public five-year benchmark](../benchmarks/README.md).

| Configuration | Elapsed time | Mean whole-device GPU use |
| --- | ---: | ---: |
| CPU, stock IMS | 5 h 17 min 03 s | — |
| Original CUDA solver | 1 h 01 min 20 s | 36.76% |
| Optimized CUDA solver | 48 min 00 s | 48.65% |
| Optimized solver with CUDA NPF/STO assembly | 33 min 54 s | 69.92% |

The last run was 9.35× as fast as CPU and 1.81× as fast as the original CUDA implementation. Maximum absolute head difference from CPU was 0.000135 m. GPU use includes other applications. Each configuration ran once.

### Short PEST++ IES test

A separate synthetic 40,000-cell DISV model had 16 barriers, a conductivity contrast of 10⁶, variable recharge, GHB and DRN. PEST++ IES 5.2.25 ran six members including base, one update, seed 61224, initial λ = 1, the full ensemble and no observation noise. Each session comprised 12 forward simulations of five time steps. All variants solved the linear systems on an RTX 3070 Ti.

| Variant | Session times (s) | Mean (s) |
| --- | ---: | ---: |
| Original CUDA solver | 44.54, 41.53 | 43.04 |
| Optimized multigrid with CPU assembly | 36.24, 35.95 | 36.10 |
| Optimized multigrid with GPU assembly | 37.15, 41.24 | 39.19 |
| Same with cached workspace | 36.87, 35.36 | 36.11 |
| Cached workspace and shared CUDA stream | 37.62, 40.34 | 38.98 |

Assembly setup fell from 1.467 to 0.139 s per session (90.5%). The total time difference of 0.21 s was smaller than the variation between repeats. System load was higher in the final pair. The PyTorch allocation peak stabilized at 51.3 MiB from the second forward run onward with stream reuse. This metric covers worker allocations only.

Heads, drain discharge and fitted parameters matched exactly across all four optimized variants. A separate run through the IES launcher checked all 256 assembly stages against native MODFLOW across 16 forward simulations. Matrix and right-hand-side differences were zero.

### Direct simulation on three devices

The generated [60-day IES example](IES.md) has 40,000 cells and daily recharge changes. One forward simulation on each device took 2.78 s on stock CPU IMS, 3.14 s on NVIDIA RTX 3070 Ti and 18.69 s on integrated AMD Radeon Graphics (gfx1036). Across all 60 saved steps, both GPU runs differed from CPU by at most 2.04 × 10⁻⁹ m in head and 2.56 × 10⁻⁷ m³/day in drain discharge. CPU was fastest here. This check covers one integrated Radeon device.

For new models, compare heads, fluxes, water budgets and convergence with a stock CPU run. Check the full workflow time, including setup and output.
