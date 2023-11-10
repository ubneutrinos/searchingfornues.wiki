1. Make a PR to `searchingfornues/v30genie`.
1. Herb will ask for a document to post on docdb documenting the changes, so please prepare it.
1. Review the PR, then merge.
1. Create a clean `uboonecode` area based on the latest release.
1. Check out `uboonecode` and `ubana` from the release tag.
1. Create a new `ubana` feature branch off the MCC9 development branch `v08_00_00_br`.
1. Remove the `searchingfornues` package and replace it with the version in our repo (`searchingfornues/v30genie`).
1. From the base `ubana` directory (whose git still points to the `searchingfornues` version in `ubana`) review the changes.
1. Once happy, commit the `searchingfornues` changes from the PR to `ubana`.
1. Push the commit to `ubana` github.
1. Run the integration tests.
1. If all of them pass, ask Herb to please consider the `ubana` feature branch for the next release.


Example recipe
```
source /cvmfs/uboone.opensciencegrid.org/products/setup_uboone_mcc9.sh
mkdir searchingfornues-v08_00_00_75
cd searchingfornues-v08_00_00_75
setup uboonecode v08_00_00_75 -q e17:prof
mrb newDev
source localProducts_larsoft_v08_05_00_22_e17_prof/setup
cd srcs
mrb g -t UBOONE_SUITE_v08_00_00_75 ubana
mrb g -t UBOONE_SUITE_v08_00_00_75 uboonecode
mrbsetenv
mrb i -j 10
cd ubana/
git checkout -b v08_00_00_br -t origin/v08_00_00_br
git checkout -b feature/cerati_searchingfornues-v76
cd ubana/
rm -rf searchingfornues/
git clone git@github.com:ubneutrinos/searchingfornues.git
cd ..
git status
git add -u #and also add any new untrcked file
git commit -m "changes from searchingfornues PRs 27,31,32"
cd ..
mrb t -j 10
cd ubana
git push origin feature/cerati_searchingfornues-v76
```