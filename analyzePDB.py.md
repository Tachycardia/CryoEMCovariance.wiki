## AnalyzePDB

This is the main script of the suite. It handles the specified pdb files and calls the appropriate scripts to process the data.

Classes from other CryoEMCovariance scripts are instantiated in the following order:

* [ComparePDB](https://github.com/Tachycardia/CryoEMCovariance/wiki/comparePDB.py)
* [PDBReader](https://github.com/Tachycardia/CryoEMCovariance/wiki/PDBReader.py)
* [GenerateDistanceMatrix](https://github.com/Tachycardia/CryoEMCovariance/wiki/generateDistanceMatrix.py)
* [GenerateDifferenceMatrix](https://github.com/Tachycardia/CryoEMCovariance/wiki/generateDifferenceMatrix.py)
* [GenerateCovarianceMatrix](https://github.com/Tachycardia/CryoEMCovariance/wiki/generateCovarianceMatrix.npy)
* [PlotGenerator](https://github.com/Tachycardia/CryoEMCovariance/wiki/plotGenerator.py)
* [PlotDashboard](https://github.com/Tachycardia/CryoEMCovariance/wiki/plotDashboard.py)


### \_\_init\_\_(self)

Initialization function. Handles CLI flags and inputs, instantiates a logger, and runs the main analyses functions.
Flags and usage can be found in the [README.md](https://github.com/Tachycardia/CryoEMCovariance/blob/master/README.md).
