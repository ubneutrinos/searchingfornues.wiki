### [POT counting - DocDB 20716](https://microboone-docdb.fnal.gov/cgi-bin/private/RetrieveFile?docid=20716&filename=JanuaryTutorials_POTcounting_22_01_19.pdf&version=1)

(1) Overlay MC: the output NTuple from the `NeutrinoSelectionFilter_module` contains a TTree `nuselection/SubRun` which contains:

```
======> EVENT:0
 run             = 5464
 subRun          = 30
 pot             = 3.38921e+15

```

The integral of the `pot` variable for the entire sample reflects the POT in the overlay MC dataset.

(2) Off-beam DATA:

(3) On-beam DATA:

For an example of how to POT scale in jupyter / matplotlib, see this [example](https://github.com/davidc1/Documentation/blob/master/POTnormalization.ipynb) notebook.