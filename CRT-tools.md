### CRT Veto

CRT veto run as filter before neutrino selection module. It produces an `art::Assns<crt::CRTHit, recob::OpFlash>`.

In the `NeutrinoSelectionFilter_module.cc` it is loaded if and only if the producer `CRTVetoproducer` is non-empty in thie fhicl configuration.

If this string is filled, then CRT veto information is stored in the TTree:

```c++
  // Grab CRT veto information if available                                                                                                                                                                 
  if (fCRTVetoproducer != "") {
    art::Handle< art::Assns<crt::CRTHit,recob::OpFlash,void> > crtveto_h;
    e.getByLabel(fCRTVetoproducer,crtveto_h);
    _crtveto = crtveto_h->size();
    if (_crtveto == 1)
      _crthitpe = crtveto_h->at(0).first->peshit;
  }// if the CRT veto label has been defined       
```

The analysis NTuple branches storing this information are:

```
_tree->Branch("_crtveto" ,&_crtveto ,"crtveto/I" );
_tree->Branch("_crthitpe",&_crthitpe,"crthitpe/F");
```

With `crtveto` set to 1 or 0 if the event is vetoed or not, respectively, and `crthitpe` set to the PE of the CRT hit that vetoed the event (set to 0 by default).

Two different configurations are setup, one for on-beam running:

```
# BNB beam on
UBCRTCosmicFilterBNBON: @local::UBCRTCosmicFilter
UBCRTCosmicFilterBNBON.BeamStart: 3.19
UBCRTCosmicFilterBNBON.BeamEnd:   4.87
```

And one for off-beam:

```
# BNB beam off
UBCRTCosmicFilterBNBOFF: @local::UBCRTCosmicFilter
UBCRTCosmicFilterBNBOFF.BeamStart: 3.57
UBCRTCosmicFilterBNBOFF.BeamEnd:   5.25
```

Which are reflected in the fhicl-files `run_neutrinoselectionfilter_run3_onbeam.fcl` and `run_neutrinoselectionfilter_run3_offbeam.fcl`