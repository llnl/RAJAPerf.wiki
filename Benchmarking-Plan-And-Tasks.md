## Tasks to complete prior to RFP. NOTE: This is a work-in-progress...

1. Set target release date for RAJA Perf & decide if we also need a RAJA release to support the RAJA Perf release
2. Determine Kernels to add or enhance
  * What work needs to be done on transport sweep kernel (FEMSWEEP)?
  * Add GPU tunings of LTIMES that use shared memory?  Anything else to add for DT?
  * Jeff G. would like to add two Geometry kernels, one from Carter and one from Overlink. NOTE: Jeff is working on releasing his standalone test codes
  * We have LED kernels ENERGY and PRESSURE. Modify or add others (e.g., hourglass filter)?
  * We have MRP kernels DEL_DOT_VEC_2D, NODAL_ACCUMULATION_3D, VOL3D, ZONAL_ACCUMULATION_3D. Modify or add others? NOTE: Brian P. is comfortable with Laghos representing Lagrange hydro
  * We have MAPP kernels CONVECTION3DPA, DIFFUSION3DPA, MASS3DEA, MASS3DPA. Modify or add others?
  * We've briefly discussed adding some kernels that represent interesting computational patterns in MCT. No work on this has been done yet.
  * We have HALO_EXCHANGE kernel variants that represent kernel fusion in MPI message packing/unpacking. NOTE: Jason thinks these are sufficient to represent the kernel fusion use case and thinks the RAJA Perf kernels are easier for vendors to work with than Comb.
  * We have EDGE3D kernel from Boba.
  * Others?
3. Determine what we want in Tier 1
  * All of Apps group?
  * Anything in Comm?
  * ???
4. Determine what we want for Tier 2
  * Additional individual kernels to look at for specific concerns?
  * Entire suite as a compiler test (e.g., Base and RAJA variant exec times within a set  threshold)
  * ???
3. Determine variables for running and generating results
  * Problem size
  * Run parameters (e.g., # thread blocks)
  * Others??
4. Determine Metrics/FOM 
  * Based on throughput plots (single node)
  * Do we need a single number for the whole suite (e.g., geometric mean of some useful quantity)?
5. Generate baseline results
  * ATS-4
  * H100
6. Write up description of benchmark. Here's an example from AMG for ATS-5: https://lanl.github.io/benchmarks/02_amg/amg.html