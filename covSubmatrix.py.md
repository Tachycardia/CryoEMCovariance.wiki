## Covariance Submatrix

Covariance matrices are axes where each index corresponds to a residue pair. A covariance submatrix is a matrix that holds all of the covariance values for a given residue pair relative to all other residue pairs. Each row/column of a covariance matrix contains this data so to form a covariance submatrix, the row simply needs to be converted from row-major format to an _n_ by _n_ matrix.

## CovSubmatrix

Takes in the mapping from rows/columns of the covariance matrix of the residue pairs, the covariance matrix, and a given residue pair. This script takes the given residue pair and extracts only the covariance values corresponding to that residue pair. Forms a new submatrix and outputs that to an .npy file.

### \_\_init\_\_(self)

Initialization function. Handles CLI inputs and instantiates a logger if called directly from the ``covSubmatrix.py`` script. If instantiated in another script, sets up logging (inheriting loggers from a super class if exists).

### generateSubmatrix(self, covMatrix, covMap, outputDirectory=None, residuePairList=None, allResidues=True, baseDirectory=None, scale=None)

Generates a submatrix for the given residuePair from the given covMatrix.

Parameters:
* covMatrix(2D np.array) - Covariance matrix
* covMap(dict(str, str)) - Dictionary with indices (str) as keys and residue pairs (str) as values
* outputDirectory(str) - String containing a path to a directory where the results will be outputted
* residuePairList(str) - String containing a list of residue pairs for which covariance submatrices will be generated
* allResidues(Boolean) - If True, generates covariance submatrices for all residue pairs in covMatrix, if False, only generates covariance submatrices based off of input in residuePairList
* baseDirectory(str) - String containing the header path to the outputDirectory (if specified) or the cov
* scale(int) - Integer that specifies the scale of the binning of the original distance difference matrices. This is used to correctly map the between the indices of covMap and the indices of covMatrix

Return:
* subMatrix(2D np.array) - One covariance submatrix (returned when only one residue pair is specified)
* subMatrixList(list(2D np.array)) - A list of covariance submatrices (returned when multiple residue pairs are specified)
