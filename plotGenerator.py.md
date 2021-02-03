## PlotGenerator

Takes in a matrix it and plots it such that for a given point on the matrix, the indices correspond to its position alongside each respective axis and the magnitude is depicted through color. 

### \_\_init\_\_(self)

Initialization function. Handles CLI inputs and instantiates a logger if called directly from the ``plotGenerator.py`` script. If instantiated in another script, sets up logging (inheriting loggers from a super class if exists).

### rescaleMatrix(self, npy, length)

Rescales a matrix to the specified dimensions by rasterizing the matrix and then averaging the color values of pixels.

Parameters:
* npy(2D np.array) - The matrix to be rescaled (must be a square matrix)
* length(int) - The desired length (of both axes) of the resulting rescaled matrix

Return: rescaledMatrix - The rescaled matrix

Return Type: 2D np.array

### plotMatrix(self, npy, fileName, scale=None, residueMapName=None)

Plots the passed matrix, outputting the plot as a mildly interactive .html file and as an image .png file.

Parameters:
* npy(2D np.array) - Matrix to be plotted
* fileName(str) - String detailing the name of the file to which the plot is outputted
* scale(int) - Integer that, if specified, will have the script rescale the matrix to a length equal to the scale
* residueMapName(str) - String specifying the name of a file containing a mapping (dictionary item) from covariance indices to residue pairs

Return: N/A

Return Type: N/A
