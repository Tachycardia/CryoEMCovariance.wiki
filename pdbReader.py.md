## PDBReader

A compilation of useful functions for reading/writing from/to PDB files.

### DataFrameToPDB(self, pdb, pdbFrame, autoName=True)

Parameters:
* pdb(str) - Name of the pdb file to be converted a Pandas DataFrame
* pdbFrame(DataFrame) - The "formatted" DataFrame (DataFrame stripped to only lines pertaining to common residues)
* autoName(Boolean) - Boolean, if true, will automatically name the pdb file in the format of '<pdb filename>Formatted.pdb'

Return: fileName - Name of the pdb file created

Return Type: str

### PDBToDataFrame(self, pdb)

Takes in a String detailing the relative path of a pdb file. Reads information into a Pandas DataFrame. Returns DataFrame.

Parameters:
* pdb(str) - String specifying the relative path of the pdb file to be converted into a Pandas DataFrame

Return: pdbFrame - Pandas DataFrame containing data from the given pdb file

Return Type: DataFrame

### PDBToCSV(self, pdb)

Takes in a String detailing the relative path of a pdb file. Writes informnation into a csv file along with hardcoded headers. Returns a String path to the csv file.

Parameters:
* pdb(str) - String specifying the relative path of the pdb file.

Return: pdbCSV - String specifying path to the resulting csv file

Return Type: str


