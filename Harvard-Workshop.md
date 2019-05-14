Goals [please edit/add]:

* MCC9.0 overlay gains. Preliminary: [220,242,238] e-/ADC on U,V,Y planes respectively. U plane suspiciously low...
* ACPT integration in `SliceId` tool.
* Persist Chi2 score in event. 
* Pi0 rejection likelihood.
* Truth level v13 vs. v12 nue comparison. How is our nue central value changing?
* Run1 vs. Run3 numu and nue selection status w/ and w/o CRT tools.
* Implement MC -> RECO offset function [and vice-versa] in `CommonDef` directory.
* Understand if shower starting point from the trackfitter is a useful piece of information
* Resurrect the Likelihood ratio test for the dE/dx 


Samples [v12]:

NTuples: `/uboone/data/users/davidc/searchingfornues/v08_00_00_12/0509/`

1. BNB (data)  : `data_bnb_optfilter_C1_5e19_goodruns_v08_00_00_12_reco2.root` 
2. EXT (data)  : `data_extbnb_mcc9.0_v08_00_00_12_run1_reco2.root`
3. nue (MC)    : `prodgenie_bnb_intrinsic_nue_uboone_overlay_mcc9_TESTv12_C1_reco2.root` 
4. numu (MC)   : `prodgenie_bnb_nu_uboone_overlay_mcc9_postCSU_v08_00_00_12_run1_reco2.root`
5. NC pi0 (MC) : `prodgenie_nc_pi0_uboone_overlay_mcc9_v08_00_00_12_reco2.root`
6. dirt (MC)   : `prodgenie_bnb_dirt_uboone_overlay_mcc9_v08_00_00_12_run1_reco2.root`

POT scaling:

1. BNB (data)  :  POT: XX Scaling : XX
2. EXT (data)  :  POT: XX Scaling : XX
3. nue (MC)    :  POT: XX Scaling : XX
4. numu (MC)   :  POT: XX Scaling : XX
5. NC pi0 (MC) :  POT: XX Scaling : XX
6. dirt (MC)   :  POT: XX Scaling : XX

Samples [v13]:

NTuples: `/uboone/data/users/davidc/searchingfornues/v08_00_00_13/0512`

1. BNB (data)  : `data_bnb_optfilter_C1_5e19_goodruns_mcc9.0_new_reco2.root` 
2. EXT (data)  : `data_extbnb_mcc9.0_v08_00_00_13_new_run1_reco2.root`
3. nue (MC)    : `prodgenie_bnb_intrinsic_nue_uboone_overlay_mcc9.0_C1_reco2.root` 

POT scaling:

1. BNB (data)  :  POT: XX Scaling : XX
2. EXT (data)  :  POT: XX Scaling : XX
3. numu (MC)   :  POT: XX Scaling : XX