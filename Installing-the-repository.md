Currently working off of branch `proxy-test`.

```
source /grid/fermiapp/products/uboone/setup_uboone.sh
setup uboonecode v08_00_00_07 -q e17:prof
mkdir /uboone/app/users/$USER/searchingfornues
cd /uboone/app/users/$USER/searchingfornues
mrb newDev
source localProducts_larsoft_v08_05_00_04_e17_prof/setup
cd srcs
mrb g ubana
git checkout v08_00_00_07
cd ubana/ubana
git clone https://github.com/ubneutrinos/searchingfornues
cd searchingfornues
git checkout proxy-test
```
Go to `/srcs/ubana/ubana/` and add to the `CMakeLists.txt` file the following line: `add_subdirectory(searchingfornues)` at the end of the file.

Then:
```
cd /uboone/app/users/$USER/searchingfornues/build_slf6.x86_64/
mrb setenv
mrb i -j
mrbslp
```

To run go to the `searchingfornues/Selection` folder in sources, and use  `run_neutrinoselection.fcl`


