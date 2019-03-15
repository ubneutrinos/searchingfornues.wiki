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