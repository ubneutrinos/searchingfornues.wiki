### Selection code overview:

Currently this repository is meant to live in `ubana`. Instructions for installing the repository are available on the wiki page [Installing the repository](https://github.com/ubneutrinos/searchingfornues/wiki/Installing-the-repository).

This repository currently contains a `Selection` folder within which you can find:

1. NeutrinoSelectionFilter_module.cc : the filter module currently acting as a skeleton for loading pandora candidate slices and running the selection tool.
2. SelectionTools subdirectory where each selection `tool` should be placed.
3. AnalysisTools subdirectory where each analysis `tool` should be placed.
4. job subdirectory with fhicl module / tool setups and default run fhicl files.

The `NeutrinoSelectionFilter_module.cc` filter manages the analysis and selection. 

### List of `AnalysisTools` and their documentation:

1. DefaultAnalysis_tool
2. [ObviousCosmicFlashMatching_tool](https://github.com/ubneutrinos/searchingfornues/wiki/ObviousCosmicFlashMatching_tool)

### List of `SelectionTools` and their documentation:

DDD To-Do items:

0. Implement analysis TTree format/storing.
1. Add completeness / purity for slice w/ backtracking.
2. add `showerreco3d` to information available in tools.