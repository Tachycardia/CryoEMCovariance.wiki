## PDBReader

A compilation of useful functions for reading/writing from/to PDB files.

### DataFrameToPDB(self, pdb, pdbFrame, autoName=True)

Parameters:
* pdb(str) - Name of the pdb file to be converted a Pandas DataFrame
* pdbFrame(DataFrame) - The "formatted" DataFrame (DataFrame stripped to only lines pertaining to common residues)
* autoName(Boolean) - Boolean, if true, will automatically name the pdb file in the format of '<pdb filename>Formatted.pdb'

Return: fileName - Name of the pdb file created

Return Type: str

