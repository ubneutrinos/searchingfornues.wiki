Instructions from Giuseppe:

(1) Install miniconda. See: https://docs.conda.io/en/latest/miniconda.html

(2) follow the setup below:

```
conda create -n python3LEE python=3.7
conda activate python3LEE
conda install scipy
conda install scikit-learn
conda install jupyter
conda install pandas
conda install matplotlib
conda install -c conda-forge uproot==3.11.6
conda install dask-core
conda install -c conda-forge xgboost
conda install -c conda-forge shap
```
(specifying the uproot version was found to be necessary by Daniel Carber, working on ubuntu v18.04)

(3) To activate this local python setup type from the terminal:

```
conda activate python3LEE
```