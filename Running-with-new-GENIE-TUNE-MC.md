Instructions for setting up local environment w/ GENIE v30 + searchingfornues:

Instructions are modified from Steven Gardiner's

To build:
```
mkdir v08_00_00_30
cd v08_00_00_30/
source /cvmfs/uboone.opensciencegrid.org/products/setup_uboone.sh
setup uboonecode v08_00_00_30 -q e17:prof
mrb newDev
source localProducts_larsoft_v08_05_00_10_e17_prof/setup 
cd localProducts_larsoft_v08_05_00_10_e17_prof/
tar xvfz /uboone/app/users/gardiner/rw/test.tar
cd ../srcs/
mrb g ubana
cd ubana/
git checkout v08_00_00_30
cd ubana/
rm -rf searchingfornues/
git clone https://github.com/ubneutrinos/searchingfornues 
cd $MRB_BUILDDIR
mrbsetenv
mrb i -j32
```