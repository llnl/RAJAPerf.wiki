#### ATS-6 Benchmarking: 2025-07-08 Webex

* What would be most useful for applications to get from vendors w.r.t. RAJAPerf?
  * Use RAJAPerf as a performance benchmark (and also as a compiler benchmark?)
  * We should allow them to modify RAJA and RAJA Perf
    * What are the rules?
      * No API changes
      * Must do RAJA variants (can do base too) and cannot remove RAJA from code
      * Must use the same RAJA for each kernel
      * 

* How to prioritize which kernels to include in benchmarking exercises?
  * Cover gaps as much as possible in our small set of proxy-apps
  * Add a kernel to represent a MARBL case that we don't cover currently (slight modification of MASS3DEA)?
  * Stress shared memory usage by increasing order of one of the MARBL-based kernels
  * Shared memory version of LTIMES? What is covered by Kripke?
    * No usage of shared memory in Kripke
    * There is a RAJA version of LTimes with shared memory https://github.com/LLNL/RAJA/blob/develop/benchmark/ltimes.cpp#L1529-L1594. Maybe we can adapt and add it to PerfSuite.
  * Add high-dimensional tensor contraction?
  * Vendor-supplied BLAS1/2 (sparse) batched versions -- how to address

* What metrics do we want to require (FOM)?
  * Throughput plots

* Questions for Olga/benchmarking team
  * When do we have to freeze/release the code?
  * When do we have to have benchmark data?
  * How many kernels can we have in Tier 1? Tier 2?

* Tier 1 Kernels
  * FEMSWEEP (Apps) -- lots of things to make it Tier 1 ready...
  * others, if we can have more than one?

* Tier 2 Kernels
  * REDUCE_STRUCT

