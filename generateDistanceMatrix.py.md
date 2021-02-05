## Distance Matrices

Distance matrices are matrices that contain the distances between each amino acid with every other amino acid. They are symmetric across the diagonal and will have dimensions of _n_ by _n_ where _n_ is the number of residues being compared. The axes of distance matrices have indices, each corresponding to a residue.

## GenerateDistanceMatrix

This script takes in a formatted PDB file that has already been stripped down to alpha carbons and then calculates the corresponding distance matrix. It then outputs an .npy matrix containing the distance matrix in the form <PDB File Name>FormattedDistanceMatrix.npy.

### \_\_init\_\_(self)

Initialization function. Handles CLI inputs and instantiates a logger if called directly from the ``generateDistanceMatrix.py`` script. If instantiated in another script, sets up logging (inheriting loggers from a super class if exists).

### generateMatrix(self, pdb, processQuantity, path=None)

Generates a distance matrix based off of the pdb file passed. Saves it as an .npy file.

Instantiates [PDBReader](https://github.com/Tachycardia/CryoEMCovariance/wiki/PDBReader.py) for converting PDB files to pandas.DataFrames.

Parameters: 
* pdb(str) - String containing the name of the pdb file for which to generate the matrix
* processQuantity(int) - Integer specifying how many parallel processes to use in the calculation 
* path(str) - String containing the head of the path to the pdb file (where in "/path/to/file/", "/path/to/" is the head and "file/" is the tail)
              
Returns: N/A

Return Type: N/A

### calcDistances(self, pdbFrame, index1)

Runs the distance calculation for one amino acid against all other amino acids.
Stores distances in np array and returns

Parameters:
* pdbFrame(pandas.Dataframe) - Dataframe (from Pandas) containing formatted information on each residue from the pdb file
* index1(int) - The index of the residue to which the distance calculations will be relative

Return: matrixRow

Return Type: numpy.array
