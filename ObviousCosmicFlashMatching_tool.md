Stores:

flash-matching chi2 for neutrino slice [`_neutrino_score`].
flash-matching chi2 for best (lowest chi2) muon-like slice (pdg == 13) [`_obvious_flashmatch_score`].
whether the best muon-like slice (with lowest chi2) is tagged as an obvious cosmic [`_obvious_cosmic`].

```c++
    _tree->Branch("_obvious_flashmatch_score"   ,&_obvious_flashmatch_score   ,"obvious_flashmatch_score/F");
    _tree->Branch("_neutrino_score"             ,&_neutrino_score              ,"neutrino_score/F"         );
    _tree->Branch("_obvious_cosmics"            ,&_obvious_cosmics            ,"obvious_cosmics/I"         );
    _tree->Branch("_obvious_trklen"             ,&_obvious_trklen             ,"obvious_trklen/F"          );
    _tree->Branch("_obvious_startx"             ,&_obvious_startx             ,"obvious_startx/F"          );
    _tree->Branch("_obvious_starty"             ,&_obvious_starty             ,"obvious_starty/F"          );
    _tree->Branch("_obvious_startz"             ,&_obvious_startz             ,"obvious_startz/F"          );
    _tree->Branch("_obvious_endx"               ,&_obvious_endx               ,"obvious_endx/F"            );
    _tree->Branch("_obvious_endy"               ,&_obvious_endy               ,"obvious_endy/F"            );
    _tree->Branch("_obvious_endz"               ,&_obvious_endz               ,"obvious_endz/F"            );
    _tree->Branch("_obvious"                    ,&_obvious                    ,"obvious/I"                 );

```