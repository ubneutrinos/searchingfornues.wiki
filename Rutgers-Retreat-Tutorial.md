# Rutgers Retreat Tutorial

## PeLEE ntuples overview

See [presentation](https://drive.google.com/file/d/1v2Q6D_We9XKL0OiQENkzWVxzmSLDDsAP/view?usp=sharing) to SBN analysis frameworks

[Tutorial to produce ntuples from reco2 files](https://github.com/ubneutrinos/searchingfornues/wiki/Tutorial-on-re-running-reco2-and-producing-PeLEE-ntuples)

## Setting up a local analysis area

[CONDA-setup-for-python3](https://github.com/ubneutrinos/searchingfornues/wiki/CONDA-setup-for-python3)

## A basic example

This uses only a minimal set of files for Run1 open data, get them from:<br>
`/uboone/data/users/cerati/searchingfornues/tutorial/data_bnb_mcc9.1_v08_00_00_25_reco2_C1_beam_good_reco2_5e19.root`<br>
`/uboone/data/users/cerati/searchingfornues/tutorial/data_extbnb_mcc9.1_v08_00_00_25_reco2_C_all_reco2.root`<br>
`/uboone/data/users/cerati/searchingfornues/tutorial/prodgenie_bnb_nu_uboone_overlay_mcc9.1_v08_00_00_26_filter_run1_reco2_reco2.root`<br>
[BasicTutorial.ipynb](https://github.com/ubneutrinos/PELEE/blob/newmcfilteredsamples/BasicTutorial.ipynb)

## More advanced usage

[ApplySelectionTutorial.ipynb](https://github.com/ubneutrinos/PELEE/blob/newmcfilteredsamples/ApplySelectionTutorial.ipynb)<br>
[Plotter-Unified-NuMu.ipynb](https://github.com/ubneutrinos/PELEE/blob/newmcfilteredsamples/Plotter-Unified-NuMu.ipynb)<br>
[Plotter-Unified.ipynb](https://github.com/ubneutrinos/PELEE/blob/newmcfilteredsamples/Plotter-Unified.ipynb)<br>

Main upgrades needed:
* access to full set of ntuples (including specific MC samples, multiple runs, detector systematics)
* use `load_data_run123.py` to load them
* use `EvaluateDetSys.ipynb` to estimate detector uncertainties
* you may need to update the event categorization to match your analysis needs
* ... reach out to us if you have any question!

## Event display

[Gallery event display tutorial](https://cdcvs.fnal.gov/redmine/projects/uboone-physics-analysis/wiki/Gallery_Event_Display_-_How_To)<br>
Once you are setup, you can run:<br>
``evd.py -T /uboone/data/users/cerati/pelee-evds/UnblindingEvd/BNB_1eNpRun123.root``