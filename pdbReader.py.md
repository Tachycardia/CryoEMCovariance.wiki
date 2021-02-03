## PDBReader

A compilation of useful functions for reading/writing from/to PDB files.

### \_\_init\_\_(self)

Initialization function. Handles CLI inputs and instantiates a logger when the PDBReader class is instantiated.

### DataFrameToPDB(self, pdb, pdbFrame, autoName=True)

Parameters:
* pdb(str) - Name of the pdb file to be converted a Pandas DataFrame
* pdbFrame(pandas.DataFrame) - The "formatted" DataFrame (DataFrame stripped to only lines pertaining to common residues)
* autoName(Boolean) - Boolean, if true, will automatically name the pdb file in the format of '<pdb filename>Formatted.pdb'

Return: fileName - Name of the pdb file created

Return Type: str

### PDBToDataFrame(self, pdb)

Takes in a String detailing the relative path of a pdb file. Reads information into a Pandas DataFrame. Returns DataFrame.

Parameters:
* pdb(str) - String specifying the relative path of the pdb file to be converted into a Pandas DataFrame

Return: pdbFrame - Pandas DataFrame containing data from the given pdb file

Return Type: pandas.DataFrame

### PDBToCSV(self, pdb)

Takes in a String detailing the relative path of a pdb file. Writes informnation into a csv file along with hardcoded headers. Returns a String path to the csv file.

Parameters:
* pdb(str) - String specifying the relative path of the pdb file.

Return: pdbCSV - String specifying path to the resulting csv file

Return Type: str

### lineToCSV(self, line)

Converts a line from pdb format into a csv format for easy Pandas reading. Uses hard-coded character positions from the format detailed in the [Protein Data Bank documentation](http://www.wwpdb.org/documentation/file-format-content/format33/sect9.html) to discern between different properties (called Data Types in the PDB format documentation).

Parameters:
* line(str) - String of one row from a pdb file

Return: csvFormattedString - String where all PDB Data Types are listed delimited by a comma

Return Type: str

### PDBFormatLine(self, row)

Converts a Pandas DataFrame row to PDB format. Uses the format detailed in [Protein Data Bank documentation](http://www.wwpdb.org/documentation/file-format-content/format33/sect9.html), ensuring that spacing and text alignment conforms depending on the corresponding PDB Data Type.

Parameters:
* row(pandas.Series) - Pandas Series containing a DataFrame formatted row of a PDB file

Return: formattedLine - The row converted into PDB format

Return Type: str

### formatField

Helper method for formatting individual fields (PDB Data Types).
Formats field such that the text is aligned to a specified side, then adds spaces as padding.

Parameters:
* field(str) - String to be formatted
* totalLength(int) - The total length of the final String (determines how much padding is necessary)
* alignment(str) - Determines which side of the String the text will be aligned to (possible inputs are: 'left', 'right', and 'letterCenter'

Return: newField - The resulting formatted String

Return Type: str

### nSpaces(self, n)

Helper method that returns a string with _n_ spaces

Parameters:
* n(int) - Integer that determines how many spaces are in the resulting String

Return: spaces - String consisting of the specified number of spaces

Return Type: str
