### Selection code overview:

Currently this repository is meant to live in `ubana`. Instructions for installing the repository are available on the wiki page [Installing the repository](https://github.com/ubneutrinos/searchingfornues/wiki/Installing-the-repository).

This repository currently contains a `Selection` folder within which you can find:

1. NeutrinoSelectionFilter_module.cc : the filter module currently acting as a skeleton for loading pandora candidate slices and running the selection tool.
2. SelectionTools subdirectory where each selection `tool` should be placed. SelectionTools are run once for each candidate neutrino slice in an event. A single SelectionTool can be configured at run time.
3. AnalysisTools subdirectory where each analysis `tool` should be placed. AnalysisTools are run once per event, and once per candidate neutrino slice. A vector of multiple AnalysisTools can be configured at run time.
4. job subdirectory with fhicl module / tool setups and default run fhicl files.

The `NeutrinoSelectionFilter_module.cc` filter manages the analysis and selection. A vector of `AnalysisTools` can be configured to run. Each  It runs on each event and identifies, if present, the candidate neutrino slice reconstructed by pandora + flash-matching. 

A TTree (`_tree`) is produced by this module

### List of `AnalysisTools` and their documentation:

1. [DefaultAnalysis_tool](https://github.com/ubneutrinos/searchingfornues/wiki/DefaultAnalysis_tool) is always run and is responsible for filling basic event-level information and truth-level information (when running on MC) which can be used to perform efficiency / purity studies and background classifications. The Wiki page for this tool describes the variables stored in the output TTree in this tool and how to use them.
2. [ObviousCosmicFlashMatching_tool](https://github.com/ubneutrinos/searchingfornues/wiki/ObviousCosmicFlashMatching_tool). This tool is under development.

### List of `SelectionTools` and their documentation:

1. EmptySelection_tool. Does absolutely nothing. Run it if all you are interested is default selection information from the pandora + flash-matching neutrino selection.
2. Pi0Selection_tool. Currently under development.
3. [ContainmentSelection_tool](https://github.com/ubneutrinos/searchingfornues/wiki/ContainmentSelecton_tool): require containment of vertex and associated track start/end points. Allows to specify fiducialization.
4. [ShowerSelection_tool](https://github.com/ubneutrinos/searchingfornues/wiki/ShowerSelection_tool): pick the highest energy shower in the event, applying a treshold on trackscore for shower-like PFP determination.

### Mantained fhicl files.

### To-Do items:

0. Implement analysis TTree format/storing.
1. Add completeness / purity for slice w/ backtracking.
2. add `showerreco3d` to information available in tools.