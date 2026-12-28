# MODFLOW 6 CUDA · PEST GPU

**[ModelMuse GPU 5.5 · Windows x64 installer](https://github.com/vmatom/MODFLOW6-CUDA-EN/releases/download/modelmuse-gpu-5.5-preview.1/ModelMuse_GPU_5.5_Setup_x64.exe)** · [Source ZIP](https://github.com/vmatom/MODFLOW6-CUDA-EN/releases/download/modelmuse-gpu-5.5-preview.1/ModelMuse_GPU_5.5_Source.zip) · [Setup and usage](modelmuse-gpu/README.md) · [How it works](docs/FOUNDATIONS.md)

The native GPU button runs the open MODFLOW 6 model, including unsaved edits. NVIDIA CUDA has been tested on an RTX 3070 Ti. AMD OpenCL is experimental. Setup downloads about 2.52 GB of verified dependencies.

**26 December 2026** · [Changelog](CHANGELOG.md) · [Newton and Radeon setup, benchmarks and limitations](docs/NEWTON.md) · [PEST++ IES](docs/IES.md)

The updated CUDA solver reuses the multigrid hierarchy on eligible DISV models. Run `Start-Newton-CUDA.cmd` to try partial GPU assembly. In IES, enable CUDA context reuse to keep the workspace between realizations. Both options are experimental.

**PEST++ IES · 40,000 cells** · [Download nine GPU runs for matched CPU tests (ZIP, 1.77 MB)](https://github.com/vmatom/MODFLOW6-CUDA-EN/raw/main/benchmarks/IES_40k_matched_CPU_GPU.zip) · [Reproduce on CPU](docs/IES.md#matched-cpu-tests)

**Original 480,000-cell DISV benchmark** · [Download the five-year model (ZIP, 9.28 MB)](https://github.com/vmatom/MODFLOW6-CUDA-EN/raw/main/benchmarks/DISV_480k_5years.zip) · [Run instructions and CPU/GPU comparison](benchmarks/README.md)

**Experimental support for NVIDIA GeForce RTX 50 Series.** In a fresh folder, `Start.cmd` selects CUDA 12.8 for RTX 50. The three original kernels compiled for `sm_120`. Numerical tests and timings used an RTX 3070 Ti. Accuracy and performance on RTX 50 hardware remain unverified. [Run the RTX 50 checks](docs/RTX50.md).

## CPU vs GPU

On the [five-year DISV model](benchmarks/README.md), one forward run took **25.05 s with CUDA** and **473.44 s on CPU**. On a separate 480,000-cell model, PEST++ IES saved **20 min 9 s** over 72 runs.

[All 14 comparisons, time differences in seconds and accuracy checks](docs/PERFORMANCE.md) · Speedup = CPU time / GPU-assisted time. Blue means the GPU was faster. Orange means the CPU was faster.

![Forward runs on five DISV models. Speedup ranged from 0.88× for 40,000 cells to 18.90× for the five-year case.](docs/assets/forward.png)

PEST and PEST++ GLM estimate parameters using sensitivities. PEST++ IES updates an ensemble. The PEST_HP row covers only the Jacobian. Compare CPU and GPU **within each row**, as the workloads differ.

![Calibration and sensitivity tests. PEST reached 4.59× on the larger case, IES reached 2.16× and 1.56×, GLM reached 1.40×, and the PEST_HP Jacobian reached 1.39×.](docs/assets/calibration.png)

The 480,000-cell IES experiment used four agents. The GUI runs realizations sequentially. GLM ran as a standalone test. The PEST_HP configurations also differed in agent count, output settings and MODFLOW version.

<details>
<summary>Particle tracking · CPU was faster for 100 and 1,000 particles, CUDA was 1.54× faster for 10,000</summary>

![Particle tracking with a precomputed flow field. Speedups were 0.14×, 0.31× and 1.54× for 100, 1,000 and 10,000 particles.](docs/assets/particles.png)

</details>

## About the application

[Build on Windows](docs/BUILD.md) · [Test results](docs/VALIDATION.md) · [Third-party notices](docs/THIRD_PARTY.md)

An experimental Windows application for running MODFLOW 6 simulations, comparing groundwater heads with the stock CPU solver and calibrating models with local PEST_HP agents or PEST++ IES. A small set of Fortran patches connects MODFLOW to a double-precision CUDA solver through callbacks. The application is independent of USGS, the PEST authors and NVIDIA.

**Source preview.** This repository contains Python, C, CUDA and OpenCL sources, a patch set and build scripts. The application requires local dependencies. A synthetic model is included. Original contributions are licensed under [GNU GPL version 3 only](LICENSE) (`GPL-3.0-only`). See [license scope](LICENSING.md).

**[How it works and preliminary results](docs/OVERVIEW.md)** · A prototype reduced runtime from 473.44 s to 25.05 s in one 480,000-cell DISV simulation. The CPU was faster on a small grid. A separate PEST_HP benchmark on a different DIS6 model took 28% less time for the parameter perturbations. Agent counts, MODFLOW versions and output settings differed. The test stopped before parameter optimization.

## What runs where

| Workflow | Computation | Main limits |
| --- | --- | --- |
| Forward simulation | Stock MF6 and IMS on CPU, or a locally built MF6 DLL with CUDA or experimental Radeon OpenCL solves | One GWF model with DIS6 or DISV. Optional single GWT with a separate IMS. GPU coupling requires DIS6 without BUY, VSC or FMI. |
| PEST++ IES | Sequential CPU and GPU comparisons, forecasts and best-model export | Requires a separate pestpp-ies.exe. See [supported inputs](docs/IES.md). |
| PEST calibration | PEST_HP coordinates agents on CPU. The model solver uses CUDA or experimental OpenCL. | Classic text PST. DIS6 supports concurrent batches of linear systems. DISV uses individual GPU jobs with a concurrency limit. |
| Auto-tuning | Times a generated workload or a small sample of the selected model | Requires one visible NVIDIA GPU with telemetry. Apply the suggestion manually and check it on your workload. |
| Export | Recreates input files from parameters, templates and supported PLPROC steps | Requires a matching PST and PAR. A Jacobian-only run does not estimate new parameters. |
| Particle tracking | MF6 PRT reference or an experimental CUDA or OpenCL kernel | Steady confined DIS6 with one time step. See [input restrictions](docs/BUILD.md#running-a-model). |

## Getting started

1. Extract the project into a short, writable ASCII path without spaces on Windows x64. You need an internet connection for the first installation and a compatible NVIDIA driver for CUDA workloads.
2. Double-click `Start.cmd`. The installer downloads about 3.06–3.36 GB, verifies checksums, prepares a private Python runtime, installs CUDA PyTorch, MODFLOW 6 and the PEST tools, then builds the native libraries. Allow about 14 GB of free space if the project, cache and temporary files share a drive.
3. Wait for the application to open. Subsequent launches work offline when the installation is complete. If interrupted, open the same file again. Progress appears in the console and in `.bootstrap/install.log`.

Use `Check.cmd` for diagnostics. See [installation details](docs/BUILD.md) for the cache, repair, manual setup and model-specific tools. Open **Forward simulation** to select a local `mfsim.nam`. For calibration also select the corresponding PST, review parameters and run the input check.

Start with a stock CPU run. Compare convergence, budgets, heads and observations before relying on GPU results. On small cases startup and transfers can dominate. The [reproducible tests](docs/VALIDATION.md) include timings and accuracy for generated cases.

Click `GPL-3.0-only` under the application name to read the license and third-party notices.

Hover over a calibration or auto-tuning field, its label or a checkbox to see a short explanation. Press **F1** in a field to show the same help. Press **Esc** to dismiss it. The title bar and Windows taskbar use the MS GEO logo.

## Working safely

- Use trusted inputs on a private machine. A calibration script can execute commands with your account privileges. Read the BAT/CMD and its dependencies before explicitly enabling it. Keep PEST_HP ports private.
- Keep model inputs, runs and exports outside the source tree where possible. Default work directories are ignored by Git. Each agent needs a working copy and additional space for outputs.
- Check `result.json`, listings and GPU diagnostics for each run. Use the monitor to stop a job. Closing the monitor leaves the job running.
- Do not share model inputs, parameters, paths or logs in public issues. Use a synthetic reproducer.

## Development

`app/` contains the application source. The offline source check needs only Python 3.11.

```bat
py -3.11 -B -X utf8 tests\check_source.py
```

The GitHub workflow checks source syntax, license files and export tool checksums. GPU, numerical and PEST tests run locally. [Build instructions](docs/BUILD.md) describe their prerequisites.
