## NTuple location:

PeLEE 1eNp events folder: `/uboone/data/users/davidc/consistency/1eNp/`

PeLEE 1e0p events folder: `/uboone/data/users/davidc/consistency/1e0p/`

Files in each subfolder: `nue.root`, `data.root`, `ext.root`, `mc.root`, `dirt.root`.

POT scaling weights per sample:
* nue: 0.00355
* ext: 0.37842
* data: 1.00000
* mc: 0.18692
* dirt: 0.42848

Run/Subrun lists are available in the directory `/uboone/data/users/davidc/consistency/` in the files `POTmc.root`, `POTnue.root`, `POTdirt.root`, `POText.root`, `POTbnb.root`. The information is contained in the `SubRun` TTree.

## NTuple content:

```
 run             = 7017
 sub             = 177
 evt             = 8851
 shr_energy_tot_cali = 0.803616
 shr_tkfit_dedx_Y = 2.18108
 reco_nu_vtx_sce_x = 138.523
 reco_nu_vtx_sce_y = 45.0918
 reco_nu_vtx_sce_z = 151.707
 reco_e          = 0.9682
 reco_e          = 0.9682
```

Shower energy and reco energy are in GeV. dE/dx is in MeV/cm. Vertex coordinates in centimeters.

## SAM definition source of MC samples:

[parenthesis denote % sample processed]

nue: 
* `prodgenie_bnb_intrinsice_nue_uboone_overlay_mcc9.1_v08_00_00_26_run3_reco2_reco2` [100%]
* `prodgenie_bnb_intrinsic_nue_overlay_run2_v08_00_00_35_run2a_reco2_reco2` [99%]
* `prodgenie_bnb_intrinsice_nue_uboone_overlay_mcc9.1_v08_00_00_26_run1_reco2_reco2` [99%]

mc:
* `prodgenie_bnb_nu_uboone_overlay_mcc9.1_v08_00_00_26_filter_run3_reco2_G_reco2` [100%]
* `prodgenie_bnb_nu_uboone_overlay_mcc9.1_v08_00_00_26_filter_run2_reco2_D1D2_reco2` [100%]
* `prodgenie_bnb_nu_uboone_overlay_mcc9.1_v08_00_00_26_filter_run1_reco2_reco2` [100%]

dirt:
* `prodgenie_bnb_dirt_overlay_mcc9.1_v08_00_00_26_run3_reco2_reco2` [100%]
* `prodgenie_dirt_overlay_v08_00_00_35_all_run2_reco2_reco2.root` [100%]
* `prodgenie_bnb_dirt_overlay_mcc9.1_v08_00_00_26_run1_reco2_reco2` [100%]