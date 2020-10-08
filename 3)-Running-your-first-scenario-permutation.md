To run parallelized GCAM scenario permutations, we use two xml file types:

### 1. base configuration file
* This file specifies paths to a base set of input files, as well as general model settings (e.g., how many model periods to run) to be read in for ALL scenarios in your permutation
### 2. permutation file
* This file specifies groups (ComponentSets) of additional sets of input files (FileSets), to be read in "on top of" your base configuration file. Each FileSet-ComponentSet combination will become its own scenario.  

