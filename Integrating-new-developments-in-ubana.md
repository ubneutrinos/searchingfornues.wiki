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
test
```