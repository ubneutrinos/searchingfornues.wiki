Instructions from Giuseppe:

(1) Install miniconda. See: https://docs.conda.io/en/latest/miniconda.html

(2) follow the setup below:

```
conda create -n mypython3new python=3.7
conda activate mypython3new
conda install scipy
conda install scikit-learn
conda install jupyter
conda install pandas
conda install matplotlib
conda install -c conda-forge uproot
conda install dask-core
conda install -c conda-forge xgboost
conda install -c conda-forge shap
```

(3) To activate this local python setup type from the terminal:

```
conda activate python3LEE
```