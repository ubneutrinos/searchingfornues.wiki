Author and contact: David Caratelli

This document describes an example XML file to produce PeLEE NTuples. The XML itself, which you may want to copy-paste to start your campaign, is available at `/uboone/app/users/davidc/v08_00_00_64/job/grid_cc0pinp_run4.xml`.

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

### Project setup:
The block of code below shows the general XML setup I use for my PeLEE NTuple production. You will need to change the following fields [currently using `XXXXXX` as placeholder]:
* `release`: this should match the release you are using (e.g. in your uboonecode tarball)
* `date`: I use this to better keep track of what jobs have been submitted when. This is used to determine the output folder where output NTuples are stored. Not a necessary feature, and you may modify the xml file to better match your bookkeeping preferences.
* `user`: your GPVM username.
* The keywords `bnb`, `ext`, and `overlay` below are used for convenience to specify a SAM dataset to be processed. You need to specify the SAM definition that you care about producing NTuples for.
* `version`: this is another bookkeeping variable. I use it to specify the path where output NTuples should go, so that in case I need to resubmit jobs in short succession I can keep track of what is what. Your preference for keeping track of submissions may differ.
* For each submission, the # of jobs should be calculated to match the total files in the SAM definition divided by the files-per-job specified (I use 10).

General notes:
* I find that specifying 2000 MB of memory is sufficient to process NTuples. This greatly increases the availability of grid nodes and means you will get your files faster!
* I tend to stick to 10 input files per job, though this is an empirical assessment and you may try to further tune this parameter.
* A very important note is that this XML is not set up to perform checks on the output, store the output NTuples in a SAM definition, or any other post-processing validations/checks. If you have suggestions for modifications to include such steps please let me know.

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

<!ENTITY overlay   "prod_extunbiased_standard_nu_overlay_run4a_reco2_WC_v08_00_00_63_pndr_reco2_reco2_goodruns_goodbeam">
<!ENTITY bnb     "bnb_on_run4a_reco2_v08_00_00_63_POT_DEBUG_run4a_reco2_beam_good" >
<!ENTITY ext     "bnb_run4a_ext_reco2_v08_00_00_63_run4a_reco2_all" >

<!ENTITY version   "XXXXXX" >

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

The examples below show what setup is used to produce overlay (of any type, e.g. generic MC, dirt, nue intrinsic, etc...), on-beam, and off-beam NTuples. These are, as an example, using Run4 data/overlay. Note that the XML references the samples as defined in the block of code above (see "ENTITY").

###Overlay:
The overlay XML has several fhicl-files in the fhicl chain used to generate universes for assessing systematics, as described above. 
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

### on-beam (BNB):

```
  <stage name="bnb">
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
    <numjobs>XXXXXX</numjobs>
    <maxfilesperjob>10</maxfilesperjob>
    <schema>gsiftp</schema> <!-- Herb's work-around -->
    <jobsub>--expected-lifetime=24h --append_condor_requirements='(TARGET.HAS_CVMFS_uboone_opensciencegrid_org==true)' -e XRD_CONNECTIONRETRY=32 -e XRD_REDIRECTLIMIT=2\
55 -e XRD_REQUESTTIMEOUT=3600 </jobsub>
    <jobsub_start>--expected-lifetime=24h --append_condor_requirements='(TARGET.HAS_CVMFS_uboone_opensciencegrid_org==true)'</jobsub_start>
  </stage>
```

### off-beam (BNB):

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
    <numjobs>XXXXXX</numjobs>
    <maxfilesperjob>10</maxfilesperjob>
    <schema>gsiftp</schema> <!-- Herb's work-around -->
    <jobsub>--expected-lifetime=24h --append_condor_requirements='(TARGET.HAS_CVMFS_uboone_opensciencegrid_org==true)' -e XRD_CONNECTIONRETRY=32 -e XRD_REDIRECTLIMIT=2\
55 -e XRD_REQUESTTIMEOUT=3600 </jobsub>
    <jobsub_start>--expected-lifetime=24h --append_condor_requirements='(TARGET.HAS_CVMFS_uboone_opensciencegrid_org==true)'</jobsub_start>
  </stage>
```

### Final syntax
You may add as many stages as you want for different campaigns. Finally, you will need to close the XML as follows.

```
  <!-- file type -->
  <filetype>&file_type;</filetype>

  <!-- run type -->
  <runtype>&run_type;</runtype>

</project>

</job>
```