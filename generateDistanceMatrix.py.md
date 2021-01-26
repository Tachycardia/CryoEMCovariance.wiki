This script takes in a formatted PDB file that has already been stripped down to alpha carbons and then calculates the corresponding distance matrix. It then outputs an .npy matrix containing the distance matrix in the form <PDB File Name>FormattedDistanceMatrix.npy.

## Distance Matrices

Distance matrices are matrices that contain the distances between each amino acid with every other amino acid. They are symmetric across the diagonal and will have dimensions of _n_ by _n_ where _n_ is the number of residues being compared.

### generateMatrix(self, pdb, processQuantity, path=None)
  Parameters: pdb(str) - String containing the name of the pdb file for which to generate the matrix
              processQuantity(int) - Integer specifying how many parallel processes to use in the calculation 
              path(str) - String containing the head of the path to the pdb file (where in "/path/to/file/", "/path/to/" is the head and "file/" is the tail)
              
  Returns: N/A

  Return Type: N/A
