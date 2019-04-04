This tool loads each PFP in the slice, queries the metadata associated to it, and if it has a track-score smaller then the user-defined threshold `_trkshrscore`, chooses the PFP as a shower candidate. The shower associated to this PFP, if it exists, is then used to determine the energy, dEdx, and distance from the neutrino vertex.

The largest energy shower in the event is selected as the nue candidate. The information below is stored in the output TTree:

```c++
_tree->Branch("_nshower",&_nshower,"nshower/I");
_tree->Branch("_shr_score" ,&_shr_score ,"shr_score/F" );
_tree->Branch("_shr_energy",&_shr_energy,"shr_energy/F");
_tree->Branch("_shr_dedx"  ,&_shr_dedx  ,"shr_dedx/F"  );
_tree->Branch("_shr_dist" ,&_shr_dist ,"shr_dist/F" );
```

Example configuration:

```
physics.filters.nuselection.SelectionTool: {
    tool_type: "ShowerSelection"
    trkshrscore: 0.9
    }
```