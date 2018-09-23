# DNA-intercalator research

This is an overview of data and script that I used in my research including where they are etc.

- My dissertation and a writeup of an initial paper can all be found in this repository.
- Software and data that I used/generated can be found
  - at the [dnatools](https://github.com/kristofarkas/dnatools) repo and
  - under `/cs/biomd/dna-intercalators` on the CCS network.

## Details about where code and data is

The `dnatools` repo is a python package and contains stuff to setup MD simulation for TIES and ESMACS
involving DNA-intercalator systems. Example scripts are in folders under `/cs/biomd/dna-intercalators` (see below).

Some of the subfolders contain scripts that are self explanatory, but here is a rundown:

1. `experimental_structures`: database of all drug-DNA crystal structure and script to filter/query it
1. `dna-quinoxaline-itercalators`: we investigated a congeneric series of intercalators and data on these
runs is here
1. folders with a PDBID: PDBs and structures of DNA-intercalators and some post processing done on them.

In general you want to look at the notebooks for how I done certain things, like docking or creating the 
hybrid structure at `dna-quinoxaline-itercalators/dna-hybrid-and-docking.ipynb`, analysed MMPBSA and TIES
data at `dna-quinoxaline-itercalators/mmpbsa-results-2/analysis.ipynb`, `dna-quinoxaline-itercalators/ties-results/analysis.ipynb`.