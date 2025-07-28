This is a work-in-progress...

Tasks to complete prior to RFP
1. Set target release date for RAJA Perf & decide if we also need a RAJA release to support the RAJA Perf release
2. Determine Kernels to add or enhance
  * Work to do on transport sweep
  * LTIMES with shared memory (new kernel or "tunings"?)
  * Geometry kernel from Jeff G. (release in progress)
  * Missing important cases for LED??
  * Missing important cases for MRP??
  * Missing important cases for MAPP??
  * Computational patterns from MCT??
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