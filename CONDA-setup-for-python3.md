Instructions from Giuseppe:

(1) Install free conda from miniforge: https://github.com/conda-forge/miniforge

(2) follow the setup below:

```
conda create -n python3LEE python=3.7
conda activate python3LEE
conda install scipy
conda install scikit-learn
conda install jupyter
conda install pandas==1.0.5
conda install matplotlib
conda install -c conda-forge uproot==3.11.6
conda install dask-core
conda install -c conda-forge xgboost
conda install -c conda-forge shap
conda install uncertainties
```
(specifying the uproot version was found to be necessary by Daniel Carber, working on ubuntu v18.04)

(3) To activate this local python setup type from the terminal:

```
conda activate python3LEE
```

## Migrating from miniconda to conda-forge

Follow steps on:
https://fermi.servicenowservices.com/kb_view.do?sysparm_article=KB0014262

First save your environment into a yaml file:
```
conda env export --from-history -n pelee > pelee.yaml
```
Then edit the file to remove the entries (and related subentries) about "channels" and "prefix".

Now you can remove miniconda. Remove the installation directory and any other related directory or file (e.g. `~/conda`).
You are ready to install the conda-forge version of conda, after downloading the script from https://github.com/conda-forge/miniforge, execute it and follow the instructions:
```
bash Miniforge3-MacOSX-x86_64.sh
```

Open a new session and check that `which conda` points to the new installation.
Recreate the environment with:
```
conda env create -f pelee.yaml
```
Activate it with:
```
conda activate pelee
```
In my case it did not checkout the correct versions of some packages so I had to revert to them:
```
conda install -c conda-forge uproot==3.11.6
conda install -c conda-forge pandas==1.0.5
```

072125: Setup for MCC10 (David C.)

```
conda create -n MCC10 python=3.9
conda activate MCC10
conda install scipy
conda install scikit-learn
conda install jupyter
conda install pandas==1.3.5
conda install matplotlib
conda install -c conda-forge uproot==4.3.7
conda install packaging
```