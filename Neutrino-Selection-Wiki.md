Currently this repository is meant to live in `ubana`.
It was built setting up `uboonecode v08_00_00 -q e17:prof` and checking out the `v08_00_00` branch of `ubana`.
The repository can be checked out within the `srcs/ubana/ubana` repository via:

    git clone https://github.com/ubneutrinos/searchingfornues

Note that the `CMakeFilesList.txt` file should be modified to include `add_subdirectory(searchingfornues)`.

Instructions for installing the repository are available on the wiki pag [Installing the repository](https://github.com/ubneutrinos/searchingfornues/wiki/Installing-the-repository).

This repository currently contains a `Selection` folder within which you can find:

1. NeutrinoSelection_module.cc : the analyzer module currently acting as a skeleton for loading pandora candidate slices and running the selection tool.
2. SelectionTools subdirectory within each selection `tool` should be placed.
3. The SelectionExample_tool.cc example, which given tracks and showers from a slice selects the slice if there is a multiplicity given then a fhicl-specified value.
4. A test fhicl file: `neutrinoselection.fcl`

ToDo items:

0. Implement analysis TTree format/storing.
1. Implement backtracking.
2. Come to a consensus on what the unit to be passed to the SelectionTool is (event, slice, PFP...)
3. Combine software tools for flash-matching, shower-reco, track-fitting, etc...