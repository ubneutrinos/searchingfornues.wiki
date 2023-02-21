Here is an example XML file to produce PeLEE NTuples:

PeLEE NTuples are produced using input Pandora Reco2 files. The XML described in this page is an example showing how to use such Reco2 to produce PeLEE NTuples, general guidance on input parameters needed for the submission, and specifics related to the processing of on-beam, off-beam, and overlay samples from different runs.

### Differences between data (on- and off-beam) and overlay:
Processing overlay NTuples requires, in addition to a fhicl-file which is responsible for running the code used to generate the NTuple output itself, a sequence of fhicl files used to produce "on-the-fly" GENIE, flux, and G4 variations necessary for assessing systematic uncertainties. This sequence of fhicl-files (which start with `run_eventweight_microboone`, are somewhat computationally intensive, in part as a consequence of the need to set up the GENIE universes. As a result, your overlay NTuples will likely take longer to generate, and be larger in file-size. The final fhicl-file in the chain for overlay is also tailored to simulation samples, as it turns on fhicl-parameters that allow to access and store truth information that is otherwise unavailable for data.

### Differences for Runs 1-2 and Runs 3+.
Because the Cosmic Ray Tagger (CRT) became available only in the middle of MicroBooNE's Run3, variables associated to it which may be of use in an analysis are available only for a subset of the MicroBooNE dataset. To account for this, two workflows exist for producing NTuples for periods with and without CRT information available, respectively. In the PeLEE framework, fhicl files mark this transition by being labeled as "Run1" and "Run3". From a practical point of view, any time one is processing data before the CRT was available (Runs 1, 2, and 3 epoch F) fhicl-files which contain the string "Run1" should be used. If one is processing fhicl-files from Run 3 epoch G and beyond, fhicl-files which contain the string "Run3" should be used. 

### Summary of which fhicl-file to use for what sample:
1. overlay Runs 1, 2, and 3 epoch F: `run_neutrinoselectionfilter_run1_overlay_cc0pinp.fcl`
2. overlay Runs 3 epoch G and beyond: `run_neutrinoselectionfilter_run3_overlay_cc0pinp.fcl`
3. on-beam Runs 1, 2, and 3 epoch F: `run_neutrinoselectionfilter_run1_data_cc0pinp.fcl`
4. on-beam Runs 3 epoch G and beyond: `run_neutrinoselectionfilter_run3_dataOFF_cc0pinp.fcl`
5. off-beam Runs 1, 2, and 3 epoch F: `run_neutrinoselectionfilter_run1_data_cc0pinp.fcl` (note: same as for on-beam!)
6. off-beam Runs 3 epoch G and beyond: `run_neutrinoselectionfilter_run3_dataOFF_cc0pinp.fcl`

Project setup:

NOTE. You will need to change the following fields [currently using `XXXXXX` as placeholder]:
* `release`: this should match the release you are using (e.g. in your uboonecode tarball)
* `date`: I use this to better keep track of what jobs have been submitted when. This is used to determine the output folder where output NTuples are stored. Not a necessary feature, and you may modify the xml file to better match your bookkeeping preferences.
* `user`: your GPVM username.
* 

```
<?xml version="1.0"?>

<!-- Production Project -->

<!DOCTYPE project [
<!ENTITY release "v08_00_00_64">
<!ENTITY file_type "mcc9">
<!ENTITY run_type "physics">
<!ENTITY name "cc0pinp">
<!ENTITY tag "devel">
<!ENTITY date "XXXXXX">
<!ENTITY user "XXXXXX">

<!ENTITY bnbr3aold  "data_bnb_mcc9.1_v08_00_00_25_reco2_G1_beam_good_reco2_1e19">
<!ENTITY bnbr3a  "run3a_beamon_run4workflow_reco2_pandora_reco2_beam_good">
<!ENTITY run4a   "prod_extunbiased_standard_nu_overlay_run4a_reco2_WC_v08_00_00_63_pndr_reco2_reco2_goodruns_goodbeam">
<!ENTITY dirt    "prod_extunbiased_bnb_dirt_overlay_run4a_reco2_v08_00_00_63_run4a_reco2_goodruns_goodbeam">
<!ENTITY bnb     "bnb_on_run4a_reco2_v08_00_00_63_POT_DEBUG_run4a_reco2_beam_good" >
<!ENTITY bnb4b   "bnb_on_run4b_reco2_v08_00_00_63_run4b_reco2_beam_good" >
<!ENTITY bnb1    "data_bnb_mcc9.1_v08_00_00_25_reco2_C1_beam_good_reco2_5e19" >
<!ENTITY ext     "bnb_run4a_ext_reco2_v08_00_00_63_run4a_reco2_all" >

<!ENTITY version   "v03" >

]>

<job>

<project name="&name;">

  <!-- Project size -->
  <numevents>10000</numevents>

  <!-- Operating System -->
  <os>SL7</os>

  <!-- Batch resources -->
  <resource>DEDICATED,OPPORTUNISTIC</resource>

  <!-- Larsoft information -->
  <larsoft>
    <tag>&release;</tag>
    <qual>e17:prof</qual>
    <local>/pnfs/uboone/resilient/users/davidc/jobs/&release;/local.tar</local>
  </larsoft>

  <!-- Project stages -->

```

Overlay:

```
  <stage name="overlay">
    <inputdef>&overlay;</inputdef>
    <fcl>run_eventweight_microboone_sep24.fcl</fcl>
    <fcl>run_eventweight_microboone_sep24_extragenieall_1.fcl</fcl>
    <fcl>run_eventweight_microboone_sep24_extragenieall_2.fcl</fcl>
    <fcl>run_eventweight_microboone_sep24_extragenieall_3.fcl</fcl>
    <fcl>run_eventweight_microboone_sep24_extragenieall_4.fcl</fcl>
    <fcl>run_neutrinoselectionfilter_run3_overlay_cc0pinp.fcl</fcl>
    <outdir>/pnfs/uboone/scratch/users/&user;/&release;/&name;/&date;/&overlay;/&version;</outdir>
    <logdir>/pnfs/uboone/scratch/users/&user;/&release;/&name;/&date;/&overlay;/&version;</logdir>
    <workdir>/pnfs/uboone/scratch/users/&user;/work/&release;/&name;/&date;/&overlay;/&version;</workdir>
    <bookdir>/uboone/data/users/&user;/book/&release;/&name;/&date;/&overlay;/&version;</bookdir>
    <datatier>reconstructed</datatier>
    <defname>&name;_&tag;_reco</defname>
    <check>0</check>
    <memory>2000</memory>
    <disk>20GB</disk>
    <numjobs>XXXXXX</numjobs>
    <maxfilesperjob>10</maxfilesperjob>
    <schema>gsiftp</schema> <!-- Herb's work-around -->
    <jobsub>--expected-lifetime=24h --append_condor_requirements='(TARGET.HAS_CVMFS_uboone_opensciencegrid_org==true)' -e XRD_CONNECTIONRETRY=32 -e XRD_REDIRECTLIMIT=2\
55 -e XRD_REQUESTTIMEOUT=3600 </jobsub>
    <jobsub_start>--expected-lifetime=24h --append_condor_requirements='(TARGET.HAS_CVMFS_uboone_opensciencegrid_org==true)'</jobsub_start>
  </stage>
```

on-beam (BNB):

```
  <stage name="bnbr4a">
    <inputdef>&bnb;</inputdef>
    <fcl>run_neutrinoselectionfilter_run3_dataON_cc0pinp.fcl</fcl>
    <outdir>/pnfs/uboone/scratch/users/&user;/&release;/&name;/&date;/&bnb;/&version;</outdir>
    <logdir>/pnfs/uboone/scratch/users/&user;/&release;/&name;/&date;/&bnb;/&version;</logdir>
    <workdir>/pnfs/uboone/scratch/users/&user;/work/&release;/&name;/&date;/&bnb;/&version;</workdir>
    <bookdir>/uboone/data/users/&user;/book/&release;/&name;/&date;/&bnb;/&version;</bookdir>
    <datatier>reconstructed</datatier>
    <defname>&name;_&tag;_reco</defname>
    <check>0</check>
    <memory>2000</memory>
    <disk>20GB</disk>
    <numjobs>1900</numjobs>
    <maxfilesperjob>10</maxfilesperjob>
    <schema>gsiftp</schema> <!-- Herb's work-around -->
    <jobsub>--expected-lifetime=24h --append_condor_requirements='(TARGET.HAS_CVMFS_uboone_opensciencegrid_org==true)' -e XRD_CONNECTIONRETRY=32 -e XRD_REDIRECTLIMIT=2\
55 -e XRD_REQUESTTIMEOUT=3600 </jobsub>
    <jobsub_start>--expected-lifetime=24h --append_condor_requirements='(TARGET.HAS_CVMFS_uboone_opensciencegrid_org==true)'</jobsub_start>
  </stage>
```

off-beam (BNB):

```
  <stage name="ext">
    <inputdef>&ext;</inputdef>
    <fcl>run_neutrinoselectionfilter_run3_dataOFF_cc0pinp.fcl</fcl>
    <outdir>/pnfs/uboone/scratch/users/&user;/&release;/&name;/&date;/&ext;/&version;</outdir>
    <logdir>/pnfs/uboone/scratch/users/&user;/&release;/&name;/&date;/&ext;/&version;</logdir>
    <workdir>/pnfs/uboone/scratch/users/&user;/work/&release;/&name;/&date;/&ext;/&version;</workdir>
    <bookdir>/uboone/data/users/&user;/book/&release;/&name;/&date;/&ext;/&version;</bookdir>
    <datatier>reconstructed</datatier>
    <defname>&name;_&tag;_reco</defname>
    <check>0</check>
    <memory>2000</memory>
    <disk>20GB</disk>
    <numjobs>3200</numjobs>
    <maxfilesperjob>10</maxfilesperjob>
    <schema>gsiftp</schema> <!-- Herb's work-around -->
    <jobsub>--expected-lifetime=24h --append_condor_requirements='(TARGET.HAS_CVMFS_uboone_opensciencegrid_org==true)' -e XRD_CONNECTIONRETRY=32 -e XRD_REDIRECTLIMIT=2\
55 -e XRD_REQUESTTIMEOUT=3600 </jobsub>
    <jobsub_start>--expected-lifetime=24h --append_condor_requirements='(TARGET.HAS_CVMFS_uboone_opensciencegrid_org==true)'</jobsub_start>
  </stage>
```