Here is an example XML file to produce PeLEE NTuples:

```
<?xml version="1.0"?>

<!-- Production Project -->

<!DOCTYPE project [
<!ENTITY release "v08_00_00_64">
<!ENTITY file_type "mcc9">
<!ENTITY run_type "physics">
<!ENTITY name "cc0pinp">
<!ENTITY tag "devel">
<!ENTITY date "020723">
<!ENTITY user "davidc">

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
    <!--<local>/pnfs/uboone/resilient/users/davidc/jobs/&release;/local_nogenie.tar</local>-->
    <!--<local>/pnfs/uboone/resilient/users/davidc/jobs/&release;/local_onebyone.tar</local>-->
    <!--<local>/pnfs/uboone/resilient/users/davidc/jobs/&release;/local_nogenie_onebyone.tar</local>-->
  </larsoft>

  <!-- Project stages -->

  <stage name="run4a">
    <inputdef>&run4a;</inputdef>
    <fcl>run_eventweight_microboone_sep24.fcl</fcl>
    <fcl>run_eventweight_microboone_sep24_extragenieall_1.fcl</fcl>
    <fcl>run_eventweight_microboone_sep24_extragenieall_2.fcl</fcl>
    <fcl>run_eventweight_microboone_sep24_extragenieall_3.fcl</fcl>
    <fcl>run_eventweight_microboone_sep24_extragenieall_4.fcl</fcl>
    <!--<fcl>run_neutrinoselectionfilter_run3_overlay_cc0pinp_GenieKnobs.fcl</fcl>-->
    <fcl>run_neutrinoselectionfilter_run3_overlay_cc0pinp.fcl</fcl>
    <outdir>/pnfs/uboone/scratch/users/&user;/&release;/&name;/&date;/&run4a;/&version;</outdir>
    <logdir>/pnfs/uboone/scratch/users/&user;/&release;/&name;/&date;/&run4a;/&version;</logdir>
    <workdir>/pnfs/uboone/scratch/users/&user;/work/&release;/&name;/&date;/&run4a;/&version;</workdir>
    <bookdir>/uboone/data/users/&user;/book/&release;/&name;/&date;/&run4a;/&version;</bookdir>
    <datatier>reconstructed</datatier>
    <defname>&name;_&tag;_reco</defname>
    <check>0</check>
    <memory>2000</memory>
    <disk>20GB</disk>
    <numjobs>610</numjobs>
    <maxfilesperjob>10</maxfilesperjob>
    <schema>gsiftp</schema> <!-- Herb's work-around -->
    <jobsub>--expected-lifetime=24h --append_condor_requirements='(TARGET.HAS_CVMFS_uboone_opensciencegrid_org==true)' -e XRD_CONNECTIONRETRY=32 -e XRD_REDIRECTLIMIT=2\
55 -e XRD_REQUESTTIMEOUT=3600 </jobsub>
    <jobsub_start>--expected-lifetime=24h --append_condor_requirements='(TARGET.HAS_CVMFS_uboone_opensciencegrid_org==true)'</jobsub_start>
  </stage>


  <stage name="dirt">
    <inputdef>&dirt;</inputdef>
    <fcl>run_eventweight_microboone_sep24.fcl</fcl>
    <fcl>run_eventweight_microboone_sep24_extragenieall_1.fcl</fcl>
    <fcl>run_eventweight_microboone_sep24_extragenieall_2.fcl</fcl>
    <fcl>run_eventweight_microboone_sep24_extragenieall_3.fcl</fcl>
    <fcl>run_eventweight_microboone_sep24_extragenieall_4.fcl</fcl>
    <!--<fcl>run_neutrinoselectionfilter_run3_overlay_cc0pinp_GenieKnobs.fcl</fcl>-->
    <fcl>run_neutrinoselectionfilter_run3_overlay_cc0pinp.fcl</fcl>
    <outdir>/pnfs/uboone/scratch/users/&user;/&release;/&name;/&date;/&dirt;/&version;</outdir>
    <logdir>/pnfs/uboone/scratch/users/&user;/&release;/&name;/&date;/&dirt;/&version;</logdir>
    <workdir>/pnfs/uboone/scratch/users/&user;/work/&release;/&name;/&date;/&dirt;/&version;</workdir>
    <bookdir>/uboone/data/users/&user;/book/&release;/&name;/&date;/&dirt;/&version;</bookdir>
    <datatier>reconstructed</datatier>
    <defname>&name;_&tag;_reco</defname>
    <check>0</check>
    <memory>2000</memory>
    <disk>20GB</disk>
    <numjobs>700</numjobs>
    <maxfilesperjob>10</maxfilesperjob>
    <schema>gsiftp</schema> <!-- Herb's work-around -->
    <jobsub>--expected-lifetime=24h --append_condor_requirements='(TARGET.HAS_CVMFS_uboone_opensciencegrid_org==true)' -e XRD_CONNECTIONRETRY=32 -e XRD_REDIRECTLIMIT=2\
55 -e XRD_REQUESTTIMEOUT=3600 </jobsub>
    <jobsub_start>--expected-lifetime=24h --append_condor_requirements='(TARGET.HAS_CVMFS_uboone_opensciencegrid_org==true)'</jobsub_start>
  </stage>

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