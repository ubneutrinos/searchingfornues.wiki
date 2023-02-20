Here is an example XML file to produce PeLEE NTuples:

'''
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

'''