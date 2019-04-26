### POT counting tool ###
Jupyter notebook and brief instructions are available here: https://github.com/soleti/lee_mcc9/blob/master/POT%20counting.ipynb


### [POT counting - DocDB 20716](https://microboone-docdb.fnal.gov/cgi-bin/private/RetrieveFile?docid=20716&filename=JanuaryTutorials_POTcounting_22_01_19.pdf&version=1)

(1) Overlay MC: the output NTuple from the `NeutrinoSelectionFilter_module` contains a TTree `nuselection/SubRun` which contains:

```
======> EVENT:0
 run             = 5464
 subRun          = 30
 pot             = 3.38921e+15

```

The integral of the `pot` variable for the entire sample reflects the POT in the overlay MC dataset.

(2) Off-beam DATA:

```
-bash-4.1$ python /uboone/app/users/zarko/getDataInfo.py -d data_extbnb_mcc9.0_csu_run1_reco2 -v2
Definition data_extbnb_mcc9.0_csu_run1_reco2 contains 15601 files
           EXT         Gate2        E1DCNT        tor860        tor875   E1DCNT_wcut   tor860_wcut   tor875_wcut
    16690466.0    26999084.0    27135331.0     1.145e+20     1.143e+20    24938617.0     1.132e+20      1.13e+20
```

(3) On-beam DATA:

```
-bash-4.1$ python /uboone/app/users/zarko/getDataInfo.py -d data_bnb_optfilter_C1_5e19_v08_00_00_09_reco2 -v2
Definition data_bnb_optfilter_C1_5e19_v08_00_00_09_reco2 contains 14893 files
           EXT         Gate2        E1DCNT        tor860        tor875   E1DCNT_wcut   tor860_wcut   tor875_wcut
     6305838.0    12396273.0    12401519.0     5.293e+19     5.287e+19    11681542.0     5.236e+19      5.23e+19
```

EXT off-beam should be scaled to BNB on-beam based on the variable `E1DCNT_wcut`. E.g. 11806337/23144618 = 0.510
MC overlay should be scaled to match the field under the on-beam variable `tor875_wcut`.

### Summary for various datasets:

(1) uboonecode v08_00_00_10:

* on-beam data: `data_bnb_optfilter_C1_5e19_v08_00_00_09_reco2` scaling = 1.
* off-beam data: `data_extbnb_mcc9.0_csu_run1_reco2` scaling = 0.468
* overlay MC: `prodgenie_bnb_nu_uboone_overlay_mcc9_postCSU_v08_00_00_10_run1_reco2` scaling = 0.328

(2) uboonecode v08_00_00_12:

* on-beam data: `data_bnb_optfilter_C1_5e19_goodruns_v08_00_00_12_reco2` POT : 4.547e+19 / trig : 35111610. scaling = 1. 
* off-beam data: `data_extbnb_mcc9.0_v08_00_00_12_run1_reco2` : 1.578e+20 POT / trig : 10096723. scaling = 0.287
* overlay MC: `prodgenie_bnb_nu_uboone_overlay_mcc9_postCSU_v08_00_00_12_run1_reco2` POT : 11.31 E19 scaling = 0.402

### Plotting example for POT normalization of histograms in python:

For an example of how to POT scale in jupyter / matplotlib, see this [example]
(https://github.com/davidc1/Documentation/blob/master/POTnormalization.ipynb) notebook.

### Script to write a run/subrun txt file to feed to the POT counting tool ###
This Python script creates a txt file with a the run/subrun list.
```python
import uproot

folder = "nuselection"
tree = "SubRun"
filename = "namefile.root"
subrun_tree = uproot.open(filename)[folder][tree]
df = subrun_tree.pandas.df(["run", "subRun"])
df.to_csv(r'run_subrun.txt', header=None, index=None, sep=' ')
```
Then, you can feed this list to the POT counting tool with:
`/uboone/app/users/zarko/getDataInfo.py -v 2 --run-subrun-list run_subrun.txt`