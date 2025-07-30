## Tasks to complete prior to RFP. NOTE: This is a work-in-progress...

1. Set target release date for RAJA Perf & decide if we also need a RAJA release to support the RAJA Perf release
2. Determine Kernels to add or enhance
  * What work needs to be done on transport sweep kernel (FEMSWEEP)?
     * Working on mesh generator to be able to scale the problem size. Goal by mid-August.
     * Provide CPU and GPU optimized versions of the kernel. CPU is more difficult due to choosing portable vector intrinsics.
  * Add GPU tunings of LTIMES that use shared memory?  Anything else to add for DT?
  * We would like to add two Geometry kernels, one from Carter and one from Overlink. NOTE: releasing standalone test codes is in progress
  * We have LED kernels ENERGY and PRESSURE. Modify or add others (e.g., hourglass filter)?
     * Sparse data access patterns via indirection array (could be coordinated with MCT)
     * Scans, Atomics, Reductions are important
  * We have MRP kernels DEL_DOT_VEC_2D, NODAL_ACCUMULATION_3D, VOL3D, ZONAL_ACCUMULATION_3D. Modify or add others? NOTE: Brian P. is comfortable with Laghos representing Lagrange hydro
  * We have MAPP kernels CONVECTION3DPA, DIFFUSION3DPA, MASS3DEA, MASS3DPA. Modify or add others?
     * Add variant of MASS3DPA with atomics (non-atomic version is represented in Laghos)
     * Add higher-order variants akin to what we do to support sweeps over thread-block sizes
  * We've briefly discussed adding some kernels that represent interesting computational patterns in MCT. No work on this has been done yet.
  * We have HALO_EXCHANGE kernel variants that represent kernel fusion in MPI message packing/unpacking. NOTE: these should be sufficient to represent the kernel fusion use case and thinks the RAJA Perf kernels are easier for vendors to work with than Comb.
  * We have EDGE3D kernel from Boba.
  * Others?
     * Random Access (IBM research)? GUPS for random access as a micro-benchmark (how to work this in?)
3. Determine what we want in Tier 1
  * All of Apps group?
  * Anything in Comm?
  * ???
4. Determine what we want for Tier 2
  * Additional individual kernels to look at for specific concerns?
  * Entire suite as a compiler test (e.g., Base and RAJA variant exec times within a set threshold)
  * ???
3. Determine variables for running and generating results
  * Problem size
  * Run parameters (e.g., # thread blocks)
  * Others??
4. Determine Metrics/FOM 
  * Based on throughput plots (single node)
  * Do we need a single number for the whole suite (e.g., geometric mean of some useful quantity)?
  * Weights? Streaming is important, shared memory is important. What else?
  * Write-up on RFP for ATS-5 useful to gain insight?
5. Generate baseline results
  * ATS-4
  * H100
6. Write up description of benchmark. Here's an example from AMG for ATS-5: https://lanl.github.io/benchmarks/02_amg/amg.html