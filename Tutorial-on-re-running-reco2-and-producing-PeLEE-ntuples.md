This is a brief tutorial to run PeLEE code on a nue intrinsic file. It also gives some instructions to re-run reconstruction.

Login to a gpvm and run the following to setup the uboonecode release (see also the [Installing-the-repository](Installing-the-repository) page):

    mkdir pelee-tutorial
    cd pelee-tutorial/
    source /grid/fermiapp/products/uboone/setup_uboone_mcc9.sh
    setup uboonecode v08_00_00_33 -q e17:prof
    mrb newDev
    source localProducts_larsoft_v08_05_00_11_e17_prof/setup
    cd srcs/

Now add the searchingfornues code, and a small update to the Calorimetry module in larreco. Compile the code.

    mrb g -t UBOONE_SUITE_v08_00_00_33 ubana
    cd ubana/ubana
    rm -rf searchingfornues
    git clone git@github.com:ubneutrinos/searchingfornues.git
    cd searchingfornues/
    git checkout -b v30genie -t origin/v30genie
    cd $MRB_TOP/srcs
    mrb g -t v08_04_00_10 larreco
    cp /uboone/app/users/davidc/v08_00_00_33/srcs/larreco/larreco/Calorimetry/Calorimetry_module.cc larreco/larreco/Calorimetry/
    cd $MRB_BUILDDIR
    mrbsetenv
    mrb i -j 10

At this point we can run the code. First we need to locate an input file. Datasets are listed from the [AnalysisTools page](https://microboone-exp.fnal.gov/at_work/AnalysisTools/). We are interested in the reco2 dataset, that you can find by clicking on the number in the first column in pages like [this one](https://microboone-exp.fnal.gov/at_work/AnalysisTools/mc/mcc9.0/details_june2019_v16.html). The tool used in MicroBooNE to manage datasets is called `samweb` and its usage is described in the [User Guide](https://cdcvs.fnal.gov/redmine/projects/sam/wiki/User_Guide_for_SAM).

    samweb list-files "defname:prodgenie_bnb_intrinsice_nue_uboone_overlay_mcc9.1_v08_00_00_26_run1_reco2_reco2"
    samweb locate-file PhysicsRun-2016_6_7_15_41_44-0006506-00135_20160608T021957_ext_unbiased_20160608T043254_merged_gen_20190426T005218_eventweight_20190426T010929_g4_dets_8dbefd99-e630-4627-a265-127369d0f26a.root
    ln -s /pnfs/uboone/overlay/uboone/reconstructed/prod_v08_00_00_26/prodgenie_bnb_intrinsice_nue_uboone_overlay_mcc9.1_v08_00_00_26/run1_reco2/PhysicsRun-2016_6_7_15_41_44-0006506-00135_20160608T021957_ext_unbiased_20160608T043254_merged_gen_20190426T005218_eventweight_20190426T010929_g4_dets_8dbefd99-e630-4627-a265-127369d0f26a.root inputfile.root

In case the original file is not staged on disk, a copy can by found at `/uboone/data/users/cerati/tutorial-searchingfornues/`.
Now we are ready to run the ntuple maker on the input file. The ntuple will be located in a file called neutrinoselection_filt.root; feel free to open it interactively and browse its content.

    lar -c ubana/ubana/searchingfornues/Selection/job/run_neutrinoselectionfilter_run1_overlay_cc0pinp.fcl -s inputfile.root -n 1
    root -l neutrinoselection_filt.root

Now, if you are doing some reco work and make a change to the reconstruction you may want to test its impact. You can do this by re-running the standard reco2 fcl file on your favorite input. Then you could also re-produce a PeLEE ntuple on the re-reco file. More on the standard fcl files in the MCC9 workflow are at [this page](https://cdcvs.fnal.gov/redmine/projects/uboone-physics-analysis/wiki/MCC9_Production_Fhicls).

    lar -c reco_uboone_mcc9_8_driver_overlay_stage2.fcl -n 1 -s inputfile.root -o rereco-test.root --process-name rereco

You may want to chat vertexing, and take as input the true vertex. You can use this recipe to do it. Note that I have not tried to make PeLEE ntuples on the output, and I suspect it won't work right away due to different module labels.

    mrb g -t UBOONE_SUITE_v08_00_00_33 ubreco
    cp /uboone/app/users/cerati/pelee-tutorial/srcs/ubreco/ubreco/MicroBooNEPandora/TrueVertexProducer_module.cc ubreco/ubreco/MicroBooNEPandora/
    cp /uboone/app/users/cerati/pelee-tutorial/srcs/ubreco/ubreco/MicroBooNEPandora/CMakeLists.txt ubreco/ubreco/MicroBooNEPandora/
    mrbsetenv
    mrb i -j 10
    cp /uboone/app/users/cerati/pelee-tutorial/srcs/reco_uboone_overlay_mcc9_8_pandora_reprocess_test.fcl .
    lar -c reco_uboone_overlay_mcc9_8_pandora_reprocess_test.fcl -s inputfile.root -n 1
