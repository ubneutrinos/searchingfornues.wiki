## Instructions for uboonecode v08_00_00_60

Since `uboonecode v08_00_00_60` our repository is present in release as a subpackage of `ubana`. However, we prefer to keep working with our own github repository. The plan is to update the central `ubana` version as needed. 

### IMPORTANT!
The following recipe removes the `searchingfornues` package in `ubana` and replaces it with the one from our repository. Please commit your changes from inside the `searchingfornues` (which points to our github), not from the `ubana` directory (which points to the central `ubana` repository)!

### Installation Recipe
Currently working off of branch `v30genie`.

```
source /grid/fermiapp/products/uboone/setup_uboone_mcc9.sh
setup uboonecode v08_00_00_60 -q e17:prof
mkdir /uboone/app/users/$USER/searchingfornues
cd /uboone/app/users/$USER/searchingfornues
mrb newDev
source localProducts_larsoft_v08_05_00_17_e17_prof/setup
cd srcs/
mrb g -t UBOONE_SUITE_v08_00_00_60 ubana
cd ubana/ubana
rm -rf searchingfornues
git clone https://github.com/ubneutrinos/searchingfornues #or git@github.com:ubneutrinos/searchingfornues.git
cd searchingfornues/
git checkout -b v30genie -t origin/v30genie
cd $MRB_TOP/srcs
cd $MRB_BUILDDIR
mrbsetenv
mrb i -j
mrbslp

```

## Instructions for uboonecode v08_00_00_33

Since `uboonecode v08_00_00_33` our repository is present in release as a subpackage of `ubana`. However, we prefer to keep working with our own github repository. The plan is to update the central `ubana` version as needed. 

### IMPORTANT!
The following recipe removes the `searchingfornues` package in `ubana` and replaces it with the one from our repository. Please commit your changes from inside the `searchingfornues` (which points to our github), not from the `ubana` directory (which points to the central `ubana` repository)!

### Installation Recipe
Currently working off of branch `v30genie`.

```
source /grid/fermiapp/products/uboone/setup_uboone.sh
setup uboonecode v08_00_00_33 -q e17:prof
mkdir /uboone/app/users/$USER/searchingfornues
cd /uboone/app/users/$USER/searchingfornues
mrb newDev
source localProducts_larsoft_v08_05_00_10_e17_prof/setup
cd srcs/
mrb g -t UBOONE_SUITE_v08_00_00_33 ubana
cd ubana/ubana
rm -rf searchingfornues
git clone https://github.com/ubneutrinos/searchingfornues #or git@github.com:ubneutrinos/searchingfornues.git
cd searchingfornues/
git checkout -b v30genie -t origin/v30genie
cd $MRB_TOP/srcs
mrb g -t v08_04_00_10 larreco
cp /uboone/app/users/davidc/v08_00_00_33/srcs/larreco/larreco/Calorimetry/Calorimetry_module.cc larreco/larreco/Calorimetry/.
cd $MRB_BUILDDIR
mrbsetenv
mrb i -j
mrbslp

```

## Instructions for uboonecode v08_00_00_25

Since `uboonecode v08_00_00_25` our repository is present in release as a subpackage of `ubana`. However, we prefer to keep working with our own github repository. The plan is to update the central `ubana` version as needed. 

### IMPORTANT!
The following recipe removes the `searchingfornues` package in `ubana` and replaces it with the one from our repository. Please commit your changes from inside the `searchingfornues` (which points to our github), not from the `ubana` directory (which points to the central `ubana` repository)!

### Installation Recipe
Currently working off of branch `develop`.

```
source /grid/fermiapp/products/uboone/setup_uboone.sh
setup uboonecode v08_00_00_25 -q e17:prof
mkdir /uboone/app/users/$USER/searchingfornues
cd /uboone/app/users/$USER/searchingfornues
mrb newDev
source localProducts_larsoft_v08_05_00_10_e17_prof/setup
cd srcs/
mrb g -t UBOONE_SUITE_v08_00_00_25 ubana
cd ubana/ubana
rm -rf searchingfornues
git clone https://github.com/ubneutrinos/searchingfornues #or git@github.com:ubneutrinos/searchingfornues.git
cd searchingfornues/
git checkout -b develop -t origin/develop
cd $MRB_BUILDDIR
mrbsetenv
mrb i -j
mrbslp

```
## Outdated instructions

Currently working off of branch `master`.

```
source /grid/fermiapp/products/uboone/setup_uboone.sh
setup uboonecode v08_00_00_13 -q e17:prof
mkdir /uboone/app/users/$USER/searchingfornues
cd /uboone/app/users/$USER/searchingfornues
mrb newDev
source localProducts_larsoft_v08_05_00_06_e17_prof/setup
cd srcs
mrb g ubana
cd ubana
git checkout v08_00_00_13
cd ubana
git clone https://github.com/ubneutrinos/searchingfornues
cd searchingfornues
```
Go to `/srcs/ubana/ubana/` and add to the `CMakeLists.txt` file the following line: `add_subdirectory(searchingfornues)` at the end of the file.

Then:
```
cd $MRB_BUILDDIR
mrbsetenv
mrb i -j
mrbslp
```

To run go to the `searchingfornues/Selection` folder in sources, and use  `run_neutrinoselection.fcl`


