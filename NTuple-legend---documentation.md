```

  // BASIC event information:

  int _run, _sub, _evt; // event info

  // BACKTRACKING:

  // reco PFParticle backtracking. One entry for PFParticle in the slice
  std::vector<int> _backtracked_pdg;            // PDG code of backtracked particle
  std::vector<float> _backtracked_e;            // energy of backtracked particle
  std::vector<float> _backtracked_purity;       // purity of backtracking
  std::vector<float> _backtracked_completeness; // completeness of backtracking

  // MCParticle Truth:

  // one entry per truth particle in the MCParticle `largeant` list, provided the particles are `primary` and with status code of 1.
  std::vector<int> _mc_pdg;
  std::vector<double> _mc_E;
  std::vector<double> _mc_px;
  std::vector<double> _mc_py;
  std::vector<double> _mc_pz;
  std::vector<double> _mc_vx; // start X coordinate
  std::vector<double> _mc_vy; // start Y coordinate
  std::vector<double> _mc_vz; // start Z coordinate
  std::vector<double> _mc_endx; // end X coordinate
  std::vector<double> _mc_endy; // end Y coordinate
  std::vector<double> _mc_endz; // end Z coordinate

  // MCTruth information for neutrino:

  // neutrino truth information
  float _nu_e;                  // neutrino energy [GeV]
  int _nu_pdg;                  // neutrino PDG code
  int _ccnc;                    // CC or NC tag from GENIE
  float _vtx_x, _vtx_y, _vtx_z; // neutrino interaction vertex coordinates [cm]
  float _vtx_t; // neutrino generation time                 

  // SCE and G4 generation time offsets for truth neutrino vertex [cm].
  float _xtimeoffset, _xsceoffset, _ysceoffset, _zsceoffset; // offsets for generation time and SCE

  // true if neutrino in active volume, 0 < x < 256 -116 < y < 116;  0 < z <  1036
  bool _isVtxInActive;  
  // true if neutrino in fiducial volume [10 cm]       
  bool _isVtxInFiducial; 

  // RECONSTRUCTION

  // neutrino vertx (reco)
  float _nu_vtx_x, _nu_vtx_y, _nu_vtx_z;
  // neutrino vertex SCE position corrections (reco)
  float _nu_sce_x, _nu_sce_y, _nu_sce_z;

  // NEUTRINO SELECTION:

  // does the slice pass the selection
  int _pass;          
  // number of slices in the event
  int _nslice;
  // is the event vetoed by the CRT Veto?
  int _crtveto;    
  // pe associated to CRT hit
  float _crthitpe; 

```