# Run MODFLOW 6 on a GPU from ModelMuse

This experimental Windows add-on puts a **GPU** button in the **File** toolbar beside the usual ModelMuse controls. The green Run button keeps its current solver. The add-on runs in a separate process. It does not replace the installed ModelMuse executable or change the MODFLOW program path.

![Layer 1 hydraulic head and maximum head differences for the two devices](example.png)

## First run

1. Install ModelMuse 5.5 with ModelMonitor on 64-bit Windows. Keep both executables in the same directory. Use a current NVIDIA CUDA driver or an AMD driver with OpenCL FP64 support.
2. [Download the entire repository](https://github.com/vmatom/MODFLOW6-CUDA-EN/archive/refs/heads/main.zip) and extract it to a short, writable ASCII path without spaces. The `modelmuse` directory alone is insufficient.
3. Double-click **Start-ModelMuse-GPU.cmd** in the repository root. The first run uses the project's [Windows setup](../README.md) and builds the button and a private MODFLOW 6.8.2 library locally. You need .NET Framework 4.8, an internet connection and about 15 GB of free space. The shared installer downloads about 3.1 to 3.4 GB even when using Radeon. Its NVIDIA check can report that CUDA is unavailable on an AMD-only machine. Check the device list in the add-on for Radeon.
4. If ModelMuse is already open, the helper looks for its running installation. Otherwise it checks the standard USGS directory and may ask you to locate `ModelMuse.exe`. To choose a specific installation set `MODELMUSE_EXE` to the full path before starting the helper.

## Run a saved project

**Use a copy for the first test.** Save your project before clicking **GPU**. A separate instance of ModelMuse exports the last saved version. Output files with the same names can be overwritten. Keep CPU and GPU comparisons in different folders.

- Select a graphics card and click **Run GPU**. **Refresh** scans again. The PCI address helps distinguish identical cards. The helper remembers your selection during this session.
- To reuse exported inputs, right-click **GPU** and choose **Select an existing mfsim.nam...**. This skips the export. If the project path cannot be read from the window title, the same file picker opens.
- ModelMonitor runs the solver. Check the date, `status`, `device.name`, `device.backend` and balance in `.mf6-gpu/result.json`. Review warnings in the listing. Old files may remain after a failed run.
- In **File → Import → Model Results**, select the hydraulic heads or cell budgets requested in output control. The example uses `.bhd` and `.cbc`.
- If a selected device disappears, the launcher reports an error. When no compatible device is listed, **Run on CPU** explicitly starts the bundled CPU program. In that case check `mfsim.lst`, as an old GPU report can still exist.
- **Remove GPU button** on the context menu closes the helper. It also exits after all ModelMuse windows close. Use **Start-ModelMuse-GPU.cmd** again for the next session.

## Device check and command line

From the repository root, run `Start-ModelMuse-GPU.cmd --setup-only` to build without opening ModelMuse. Then use the following commands in PowerShell. Substitute your simulation directory and a device ID returned by the first command.

```powershell
.\modelmuse\mf6.exe --list-devices
.\modelmuse\mf6.exe --device cuda:0 "C:\models\example"
.\modelmuse\mf6.exe --device opencl:0 "C:\models\example"
```

The two runs above are alternatives. The UI passes the selected hardware ID to its ModelMonitor process. The command line also accepts a current per-backend index. With no selection the launcher tries the first visible NVIDIA card, then the first supported AMD card. There is no automatic fallback to CPU.

## Scope and checks

The adapter supports one GWF on DIS or DISV, or GWF followed by one GWT on DIS with separate IMS entries and supported packages. See [input checks](../app/forward_inputs.py). DISU, multiple transports, external paths and MPI are outside this workflow. For GPU runs the working copy skips IMS inner CSV and uses `.mf6-gpu/linear.jsonl` instead. An earlier inner CSV may belong to a CPU run.

I used the MODFLOW 6 example from ModelMuse 5.5 with a three-layer DISV grid, 8,178 active cells and one time step. Both runs used the same exported inputs as the stock CPU solver. The chart shows layer 1 from the CUDA run. The differences below cover every active cell across all three layers.

| Device | Linear solver on this example | Max. absolute head difference vs. CPU | Head RMSE |
|---|---|---:|---:|
| NVIDIA GeForce RTX 3070 Ti | CUDA BiCGSTAB | 1.226 mm | 0.429 mm |
| AMD Radeon Graphics (gfx1036) | CPU BiCGSTAB with OpenCL matrix-vector products | 1.231 mm | 0.430 mm |

Both devices completed six linear solves. The printed water budget discrepancy was 0.00% in both cases. The CPU assembled the matrix on this example. AMD can also run PCG on the GPU for eligible symmetric systems. These figures describe agreement on one model. They do not establish a general speedup.

The [device selection tests](tests/test_selection.py) cover reordered and missing cards, duplicate identifiers and a driver failure. Run them with `python -B modelmuse/tests/test_selection.py`.

Independent project. ModelMuse and ModelMonitor are installed separately. See the [project license](../LICENSING.md) and [third-party notices](../docs/THIRD_PARTY.md).
