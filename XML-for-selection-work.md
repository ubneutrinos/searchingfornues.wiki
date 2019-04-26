XML for v12 samples:

```
/uboone/app/users/davidc/searchingfornues_v08_00_00_09/job/grid_shrselection_nueoverlay.xml
/uboone/app/users/davidc/searchingfornues_v08_00_00_09/job/grid_shrselection_numuoverlay.xml
/uboone/app/users/davidc/searchingfornues_v08_00_00_09/job/grid_shrselection_EXT.xml
/uboone/app/users/davidc/searchingfornues_v08_00_00_09/job/grid_shrselection_BNB.xml
```

BNB POT:

```
/uboone/app/users/zarko/getDataInfo.py  -d data_bnb_optfilter_C1_5e19_goodruns_v08_00_00_12_reco2 -v2
Definition data_bnb_optfilter_C1_5e19_goodruns_v08_00_00_12_reco2 contains 12077 files
          EXT         Gate2        E1DCNT        tor860        tor875   E1DCNT_wcut   tor860_wcut   tor875_wcut
    5470444.0    10725745.0    10730361.0     4.602e+19     4.597e+19    10096723.0     4.552e+19     4.547e+19
```

EXT POT:

```
/uboone/app/users/zarko/getDataInfo.py  -d data_bnb_optfilter_C1_5e19_goodruns_v08_00_00_12_reco2 -v2
Definition data_bnb_optfilter_C1_5e19_goodruns_v08_00_00_12_reco2 contains 12077 files
           EXT         Gate2        E1DCNT        tor860        tor875   E1DCNT_wcut   tor860_wcut   tor875_wcut
     5470444.0    10725745.0    10730361.0     4.602e+19     4.597e+19    10096723.0     4.552e+19     4.547e+19

```

MC POT:

```python
# MC POT counting

DIR = ''

POT_nue  = 0. #E19
POT_numu = 0. #E19

dfPOT_nue = read_root(DIR+'prodgenie_bnb_intrinsic_nue_uboone_overlay_mcc9_TESTv12_C1_reco2.root'\
                      ,key="nuselection/SubRun")

POT_v = dfPOT_nue['pot'].values
for POT in POT_v:
    POT_nue += POT / 1e19
print 'POT nue : %.02f E19'%POT_nue 

dfPOT_numu = read_root(DIR+'prodgenie_bnb_nu_uboone_overlay_mcc9_postCSU_v08_00_00_12_run1_reco2.root'\
                      ,key="nuselection/SubRun")

POT_v = dfPOT_numu['pot'].values
for POT in POT_v:
    POT_numu += POT / 1e19
print 'POT numu : %.02f E19'%POT_numu
```