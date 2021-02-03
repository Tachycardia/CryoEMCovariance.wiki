## Distance Difference Matrices
Distance difference matrices are simply the difference between two distance matrices. The distance matrices must have the same dimensions. The resulting distance difference matrix will also have the same dimensions. Each axis of a distance difference matrix has indices, each corresponding to a residue.

## GenerateDifferenceMatrix

Takes in two distance matrices in .npy format and calculates the difference between them. Saves the resulting distance difference matrix in .npy format. The name of the output file will be of the form <PDB Name 1>_Minus_<PDB Name 2>.npy.

### \_\_init\_\_(self)

Initialization function. Handles CLI inputs and instantiates a logger if called directly from the ``generateDifferenceMatrix.py`` script. If instantiated in another script, sets up logging (inheriting loggers from a super class if exists).

### generateMatrix(self, npy1, npy2, path=None)
Calculates a difference matrix from the passed distance matrix. Saves it as a .npy file.

Parameters:
* npy1(str) - String containing the name of the .npy file containing the first distance matrix to be analyzed
* npy2(str) - String containing the name of the .npy file containing the second distance matrix to be analyzed
* path(str) - String containing the head of the path to the pdb file (where in "/path/to/file/", "/path/to/" is the head and "file/" is the tail)

Return: differenceMatrix, differenceMatrixName

Return Type:
* differenceMatrix(2D np.array) - A 2 dimensional np.array containing the resulting distance difference matrix
* differenceMatrixName(str) - String containing the full path to the resulting distance difference matrix .npy file
