
## Covariance Matrix

## GenerateCovarianceMatrix

Takes in multiple .npy files containing distance difference matrices and calculates a covariance matrix.

### extractDistDiff(self, distDiffMatrixPath)

Helper method that extracts the distance difference values from a given difference matrix and outputs it into a list

Parameters:
* distDiffMatrixPath(str) - The path to the distance difference matrix to be "extracted"

Return: distanceDifferenceList

Return Type: np.array

### calcCovarianceMatrix(self, npyList)

Computes the covariance matrix given a list of paths to (npy files) distance difference matrices

Parameters:
* npyList(np.array(str)) - A list of strings containing paths to npy files

Return: covarianceMatrix

Return Type: 2D np.array