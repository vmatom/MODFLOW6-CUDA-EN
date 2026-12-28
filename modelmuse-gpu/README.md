# ModelMuse GPU 5.5 · Windows x64

This unofficial build adds a **GPU** button to the File toolbar in ModelMuse. It runs one MODFLOW 6 forward simulation from the model currently open, including unsaved edits. Your ordinary Run command and default MODFLOW executable remain available.

## Installation

Download **ModelMuse_GPU_5.5_Setup_x64.exe** from the [English release](https://github.com/vmatom/MODFLOW6-CUDA-EN/releases/tag/modelmuse-gpu-5.5-preview.1) or [Russian release](https://github.com/vmatom/MODFLOW6-CUDA-RU/releases/tag/modelmuse-gpu-5.5-preview.1). Both carry the same English application. Check the SHA-256 against SHA256SUMS.txt. The preview is unsigned.

Use Windows 10 or 11 x64, a current graphics driver, a working internet connection and at least 10 GB free during setup. The installer downloads about 2.52 GB from PyPI and PyTorch and verifies each package. It installs for the current user and leaves the original ModelMuse installation and file associations unchanged. Delphi and a separate Python installation are unnecessary.

## Run a model

1. Start **ModelMuse GPU** from the Start menu and open a MODFLOW 6 model.
2. Click **GPU**, choose a graphics card and click **Run GPU**. Select a separate output folder when prompted.
3. Check ModelMonitor for normal termination and the water budget. In ModelMuse press **Ctrl+M**, open the head file, select a time step and choose **Color grid**.

The GPU button handles one forward run. It skips custom batch commands, MODPATH and ZoneBudget. PEST and PEST++ workflows remain separate. Use a copy of your project and compare the results with a trusted CPU solution before using the build for production work.

## What was tested

On an NVIDIA GeForce RTX 3070 Ti, the example completed six CUDA BiCGSTAB solves. ModelMuse displayed 8,739 computed head values across three layers. The listing reported 0.00% water budget discrepancy at its displayed precision. The installed solver reproduced the original GPU build’s binary heads and cell budgets byte for byte. The controlled installation and uninstallation were tested on Windows x64.

The device list also detected AMD Radeon Graphics. OpenCL FP64 support is experimental. The installer uses CUDA 12.1 and is not intended for RTX 50 cards. The executable’s FileVersion is 5.5.0.0. The upstream ProductVersion string still reads 5.4.0.14.

## Source

[Build instructions](BUILD.md) · [Delphi integration patch](modelmuse-5.5.patch) · [Device picker](src/ModelMuse/frmGpuDeviceUnit.pas) · [Run controller](src/ModelMuse/ModelMuseGpuUnit.pas) · [Solver](gpu/solver/src) · [Installer](installer/ModelMuse_GPU_x64.iss) · [Notices](installer/notices/README.txt)

The release ZIP includes the patched Delphi sources and configured Delphi component sources. This is an independent modification, without USGS endorsement.
