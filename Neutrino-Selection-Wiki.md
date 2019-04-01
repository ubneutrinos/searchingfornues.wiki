Currently this repository is meant to live in `ubana`. Instructions for installing the repository are available on the wiki page [Installing the repository](https://github.com/ubneutrinos/searchingfornues/wiki/Installing-the-repository).

This repository currently contains a `Selection` folder within which you can find:

1. NeutrinoSelectionFilter_module.cc : the filter module currently acting as a skeleton for loading pandora candidate slices and running the selection tool.
2. SelectionTools subdirectory where each selection `tool` should be placed.
3. AnalysisTools subdirectory where each analysis `tool` should be placed.
4. job subdirectory with fhicl module / tool setups and default run fhicl files.

### List of `AnalysisTools` and their documentation:

1. [ObviousCosmicFlashMatching_tool](https://github.com/ubneutrinos/searchingfornues/wiki/ObviousCosmicFlashMatching_tool)

ToDo items:

0. Implement analysis TTree format/storing.
1. Implement backtracking.
2. Come to a consensus on what the unit to be passed to the SelectionTool is (event, slice, PFP...)
3. Combine software tools for flash-matching, shower-reco, track-fitting, etc...