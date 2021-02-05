## ComparePDB

Class that houses functions for comparing PDB files.

### \_\_init\_\_(self)

Initialization function. Handles CLI inputs, instantiates a logger, and calls ``compare()`` if called directly from the ``comparePDB.py`` script. If instantiated in another script, sets up logging (inheriting loggers from a super class if exists).

Parameters: N/A

Return: N/A

Return Type: N/A

### compare(self, pdbList, strip, inPath=None, outPath=None)

Takes in a list of paths to pdb files, compares the _n_ number of passed pdb files and keeps only the rows pertaining to common residues (residues that are shared between all pdb files passed to ``compare()``). Also removes side chains to reduce computations. Pdb files that are outputted as '<pdb filename>Formatted.pdb' (via pdbReader.py).

Instantiates the [PDBReader](https://github.com/Tachycardia/CryoEMCovariance/wiki/PDBReader.py) object for PDB/pandas.DataFrame conversions.

Parameters:
* pdbList(1-D array_like(str)) - A list of strings containing the name of the pdb files to be compared
* strip(Boolean) - Boolean which, if true, has the script remove side chains from the pdb files to minimize computations
* inPath(str) - String that specifies which path in which the pdb files exist. If none is specified, the current working directory is used
* outPath(str) - String that specifies which path to which the results will be outputted. If none is specified, the current working directory is used

### convertAminoAcidSeq(self, pdbFrame)

Converts the given Pandas DataFrame object to an amino acid sequence (Based off of the one letter protein sequence code).

Parameters:
* pdbFrame(pandas.DataFrame) - Pandas DataFrame object containing the data from the formatted pdb file