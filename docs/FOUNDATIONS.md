# What runs on the GPU in this project?

A click on **GPU** starts a forward run. Follow one linear solve through the code to see which parts come from MODFLOW 6, which come from numerical libraries and what this project adds.

## From a groundwater model to a linear system

[Michael G. McDonald and Arlen W. Harbaugh](https://pubs.usgs.gov/publication/ofr83875) documented the early modular groundwater flow model. [Christian D. Langevin, Joseph D. Hughes, Edward R. Banta, Richard G. Niswonger, Sorab Panday and Alden M. Provost](https://pubs.usgs.gov/publication/tm6A55) documented the MODFLOW 6 Groundwater Flow Model. [Richard B. Winston](https://pubs.usgs.gov/tm/tm6A29/) documented ModelMuse. These tools and their contributors form the starting point for this work.

The [native GPU button](../modelmuse-gpu/modelmuse-5.5.patch) exports the open model, including unsaved edits, and passes the selected device to ModelMonitor. The [build scripts](../native/build.py) apply project changes to a separate source tree for MODFLOW 6. The [Fortran patch](../native/patch.py) adds a C-compatible callback inside the IMS linear solver. MODFLOW still handles time stepping, package logic and output. The callback receives the sparse matrix, its row pointers and column indices, the right-hand side and the current solution.

## What the project adds

1. [Python and ctypes](../app/forward_cuda.py) connect the MODFLOW library to the solver. The worker matches each system to its model using the BMI solution vector. NumPy provides array views. A [SciPy CSR matrix](https://docs.scipy.org/doc/scipy/reference/generated/scipy.sparse.csr_matrix.html) lets the code work with nonzero coefficients. The solver computes a correction from the residual and checks the residual again after applying it.
2. [PyTorch](https://docs.pytorch.org/docs/stable/notes/cuda) provides double-precision CUDA tensors and sparse operations. The project implements [PCG and BiCGSTAB iterations](../app/torch_solver.py) and [multigrid preconditioning](../app/multigrid.py). BiCGSTAB goes back to [H. A. van der Vorst](https://doi.org/10.1137/0913035). The [Newton path](../app/newton_cycle.py) can reuse a multigrid hierarchy and replay a V-cycle with CUDA Graphs.
3. [NVIDIA NVRTC](https://docs.nvidia.com/cuda/nvrtc/) compiles project CUDA kernels at runtime. Examples include [partial matrix assembly for unconfined cells](../app/wet_assembly.cu), [Newton terms](../app/newton_assembly.cu) and [particle tracking](../app/particle_track.cu). These are distinct paths with [eligibility limits](NEWTON.md). On the [ModelMuse example](../modelmuse-gpu/README.md), the CPU assembled the matrix.
4. [AMD Radeon](../app/opencl_amd.py) uses [OpenCL](https://www.khronos.org/opencl/) and [separate kernels](../app/opencl_solver.cl). On the test model the CPU ran SciPy BiCGSTAB. Radeon performed the sparse matrix-vector products.

## Checking results and repeating runs

[Mark Bakker and co-authors](https://pubs.usgs.gov/publication/70170433) describe FloPy. I used FloPy to read binary heads, budgets and grid information and compare them against an independent run of the stock CPU executable. The [example](../modelmuse-gpu/README.md) reports the water balance and the installation checks.

For calibration the project integrates [PEST and PEST_HP](https://pesthomepage.org/programs) and [PEST++](https://pubs.usgs.gov/publication/tm7C26). John Doherty's work on PEST and the work of Jeremy White, Randall Hunt, Michael Fienen, John Doherty and the PEST++ contributors underpin this part. The [IES integration](IES.md) passes repeated forward evaluations to the solver. A [persistent worker](../app/ies_worker.py) can reuse compatible GPU workspaces while refreshing the hydraulic properties and state of each realization. Calibration is separate from a single ModelMuse run.

See also the [third-party inventory](THIRD_PARTY.md) for dependencies, notices and build tools.
