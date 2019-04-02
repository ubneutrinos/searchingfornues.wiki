This tool saves basic event level information, including truth. Below this information is presented:

```c++
    // neutrino vertx (reco)                                                                                                                                                                                       
    float _nu_vtx_x, _nu_vtx_y, _nu_vtx_z;
    // neutrino vertex SCE position corrections (reco)                                                                                                                                                             
    float _nu_sce_x, _nu_sce_y, _nu_sce_z;

    int   _run, _sub, _evt;       // event info                                                                                                                                                                    
    // neutrino information                                                                                                                                                                                        
    float _nu_e;                  // neutrino energy [GeV]                                                                                                                                                         
    int   _nu_pdg;                // neutrino PDG code                                                                                                                                                             
    int   _ccnc;                  // CC or NC tag from GENIE                                                                                                                                                       
    float _vtx_x, _vtx_y, _vtx_z; // neutrino interaction vertex coordinates [cm]                                                                                                                                  
    float _vtx_t;                 // neutrino generation time                                                                                                                                                      
    bool  _isVtxInFiducial;       // true if neutrino in fiducial volume, 0 < x < 256 -116 < y < 116;  0 < z <  1036                                                                                               
    // final state particle information                                                                                                                                                                            
    int   _nmuon;                    // is there a final-state muon from the neutrino? [1=yes 0=no]                                                                                                                
    float _muon_e, _muon_p, _muon_c; // energy, purity, completeness.                                                                                                                                              
    int   _nelec;                    // is there a final-state electron from the neutrino? [1=yes 0=no]                                                                                                            
    float _elec_e, _elec_p, _elec_c; // energy, purity, completeness.                                                                                                                                              
    int   _npi0;                     // how many pi0s are there?                                                                                                                                                   
    int   _pi0;                      // is there a final-state pi0 from the neutrino? [1=yes 0=no]                                                                                                                 
    float _pi0_e, _pi0_p, _pi0_c;    // energy, purity, completeness.                                                                                                                                              
    int   _nproton;                  // how many protons are there?                                                                                                                                                
    int   _proton;                       // is there a final-state proton from the neutrino? [1=yes 0=no]                                                                                                          
    float _proton_e, _proton_p, _proton_c;       // energy, purity, completeness.                                                                                                                                  
    int   _npion;                    // how many pions are there?                                                                                                                                                  
    int   _pion;                     // is there a final-state charged pion from the neutrino? [1=yes 0=no]                                                                                                        
    float _pion_e, _pion_p, _pion_c; // energy, purity, completeness. 
    // number of slices in the event                                                                                                                                                                               
    int _nslice;
    int _crtveto; // is the event vetoed by the CRT Veto?                                                                                                                                                          
    float _crthitpe; // pe associated to CRT hit   
    float _lep_e;                 // lepton energy (if one exists) [GeV]                                                                                                                                           
    int  _pass;                   // does the slice pass the selection                                                                                                                                             
    float _xtimeoffset, _xsceoffset, _ysceoffset, _zsceoffset; // offsets for generation time and SCE     
```