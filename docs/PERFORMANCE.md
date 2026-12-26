# CPU and GPU timings

[Back to the charts](../README.md#cpu-vs-gpu) · 26 December 2026 · AMD Ryzen 9 9950X · NVIDIA GeForce RTX 3070 Ti

**Speedup** is CPU time divided by GPU-assisted time. **Change** is GPU-assisted time minus CPU time, in seconds and as a percentage of CPU time. Negative values mean time saved. Calculations use unrounded measurements.

Each row compares two configurations for one workload. The measurements span several development builds. Each configuration ran once, except for particle tracking. CPU work, process startup and data movement can outweigh the GPU savings on short runs. Solver preconditioners and stopping checks also differ. The results describe these configurations on this machine.

## Forward simulation

| Test | CPU, s | With GPU, s | Speedup | Change, s | Change, % |
| --- | ---: | ---: | ---: | ---: | ---: |
| 480,000 cells · 5 years | 473.44 | 25.05 | 18.90× | −448.39 | −94.7 |
| 480,000 cells · variable elevations | 600.59 | 42.72 | 14.06× | −557.87 | −92.9 |
| 609,819 active cells · Newton | 19,022.52 | 2,034.26 | 9.35× | −16,988.26 | −89.3 |
| 1,000,000 cells · 4 steps | 17.42 | 3.51 | 4.97× | −13.91 | −79.9 |
| 40,000 cells · DRN | 2.78 | 3.14 | 0.88× | +0.36 | +13.1 |

These timings cover a MODFLOW run, excluding the subsequent comparison of results. The five models have different grids, time steps and output settings.

- [Five years](../benchmarks/README.md) · A steady-state initialization and 60 monthly steps with variable recharge. Maximum absolute head difference was 1.56 × 10⁻⁷ m.
- [Variable elevations](BENCHMARKS.md) · Eight confined layers, 113 daily steps, variable recharge and 1,200 drain nodes. Maximum absolute differences were 3.27 × 10⁻⁹ m in head and 1.21 × 10⁻⁶ m³/day in total drain discharge.
- [Newton](NEWTON.md) · Five layers and 189 steps over 365 days. With partial CUDA assembly, maximum absolute head difference was 0.135 mm. The 9.35× ratio uses CPU as the baseline. The gain over the original CUDA implementation was 1.81×.
- **One million cells** · Ten layers, four steps and multigrid preconditioning on GPU. Maximum absolute head difference was 1.90 × 10⁻⁸ m.
- **40,000 cells** · Both runs completed the 60-day variable recharge and drain example. The GPU-assisted run took 0.36 s longer.

## Calibration and sensitivities

| Test | CPU, s | With GPU, s | Speedup | Change, s | Change, % |
| --- | ---: | ---: | ---: | ---: | ---: |
| PEST · 480,000 cells | 308.01 | 67.13 | 4.59× | −240.88 | −78.2 |
| PEST++ IES · 480,000 cells | 2,246.83 | 1,037.94 | 2.16× | −1,208.88 | −53.8 |
| PEST++ IES · 40,000 cells | 142.61 | 91.39 | 1.56× | −51.22 | −35.9 |
| PEST++ GLM · 40,000 cells | 54.29 | 38.74 | 1.40× | −15.56 | −28.7 |
| PEST_HP · Jacobian only | 861.48 | 620.07 | 1.39× | −241.41 | −28.0 |
| PEST · 10,000 cells | 2.32 | 5.98 | 0.39× | +3.66 | +158.1 |

Run counts below are per configuration. They include the forward simulations needed for the stated task. PEST++ still runs the optimizer on CPU. A faster forward solve reduces only part of the total elapsed time.

- **PEST 18.8** · Two recharge parameters, 11 calls including the final check. Maximum absolute differences in final heads were 5.43 × 10⁻⁸ m for 480,000 cells and 1.04 × 10⁻⁸ m for 10,000 cells.
- **[PEST++ IES, 480,000 cells](BENCHMARKS.md)** · 60 days, 20 parameters, 24 members, two updates and 72 simulations. The research runner used four agents with a new process per realization. Both sessions reached a final mean objective of 4.11274. The CPU session overlapped a geometry check for about 27 s.
- **[PEST++ IES, 40,000 cells](IES.md)** · Two parameters, 12 members, three updates and 48 simulations. All 12 members participated in trial updates. Seed 61224. A serial worker reused the CUDA context between runs.
- **[PEST_HP 18.46](OVERVIEW.md)** · One DIS6 Jacobian, timed from dispatch of the first perturbation to receipt of the last of 1,692 results. The baseline is excluded. No parameter update was requested. CPU used 45 agents with MF6 6.6.2. Shared CUDA used 60 agents with MF6 6.8.2, 10 × 3 batching and different output settings. The relative L₂ difference in sensitivities was 0.184%. Several settings contributed to the timing difference.

### Standalone PEST++ GLM 5.2.25 test

The test used the serial model interface from the IES example. GLM ran outside the GUI. The 40,000-cell DISV model had 60 days of variable recharge and drains. Both configurations used identical inputs, two adjustable multipliers (hydraulic conductivity and drain conductance), seven weighted discharge observations and a zero-weight day-60 forecast.

One optimization iteration took 18 model runs per configuration. These comprised one baseline, two parameter perturbations and 15 trial steps. Timing started at worker launch and ended when GLM exited. It includes startup and excludes input preparation and post-run checks. CPU launched stock MF6 6.8.2 for each run. The CUDA worker reused its context.

Both runs reported an objective decrease from 8,429.13 to 206.495. The maximum absolute difference between fitted multipliers was 9.65 × 10⁻¹⁰. Day-60 discharge was 658.515302938 m³/day on CPU and 658.515302803 m³/day with CUDA. The two forecasts differed by 1.35 × 10⁻⁷ m³/day. Both exceeded the synthetic reference of 647.8285243 m³/day after one iteration.

## Particle tracking

| Particles | CPU, s | With GPU, s | Speedup | Change, s | Change, % |
| --- | ---: | ---: | ---: | ---: | ---: |
| 10,000 | 3.416 | 2.222 | 1.54× | −1.194 | −35.0 |
| 1,000 | 0.517 | 1.670 | 0.31× | +1.152 | +222.8 |
| 100 | 0.233 | 1.679 | 0.14× | +1.446 | +621.5 |

The flow field was computed in advance. Timings include writing and checking the CSV output. Each time is the mean of two runs. Ratios use those means. The experimental CUDA tracker was faster only in the largest of these three tests.
