## Repository Structure and Verification Flow

The original RTL files used for FPGA implementation are available in the RConvCoTM repository:

* RConvCoTM: https://github.com/Likhitha1015/RConvCoTM

The main branch of this repository contains RTL files that have passed linting and basic quality checks and are intended to serve as a stable baseline for SoC integration and further development.

Future RTL modifications and feature additions will be developed in separate branches and merged into the main branch only after successful validation and testing.

### RTL Verification Resources

The `RCTM_DV` directory (partch-04) contains all files required for RTL verification, including:

* RTL source files used during simulation.
* MNIST test images.
* Pre-generated clause data.
* Weight files required for inference verification.
* Testbench files and supporting simulation artifacts.

### Simulation Assumptions

The provided testbenches assume a BRAM read latency of **one clock cycle**. Users modifying the memory architecture should update the testbench timing accordingly.

### Image Loading Mechanism

During verification, input images are loaded through GPIO interfaces rather than direct BRAM initialization. Consequently, the signal `x_w` is used as a counter to track image-loading progress and synchronize image data transfers into the design.

### Branching Policy

* `main` contains validated and stable RTL intended for integration.
* Development and experimental changes are introduced through dedicated feature branches.
* Only RTL that has completed verification and validation is merged into `main`.
