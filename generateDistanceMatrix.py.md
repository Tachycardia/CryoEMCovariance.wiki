This script takes in a formatted PDB file that has already been stripped down to alpha carbons and then calculates the corresponding distance matrix. It then outputs an .npy matrix containing the distance matrix in the form <PDB File Name>FormattedDistanceMatrix.npy.

## Distance Matrices

Distance matrices are matrices that contain the distances between each amino acid with every other amino acid. They are symmetric across the diagonal and will have dimensions of _n_ by _n_ where _n_ is the number of residues being compared.

# generateMatrix(self, pdb, processQuantity, path=None)
