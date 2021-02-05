## EnhanceTool(Tool)

Class the imports TypeScript code for a custom tool: EnhanceTool.
This tool lets the user create a rectangular selection area that specifies a range of residue pairs to be displayed at a higher resolution. EnhanceTool extends BoxSelectTool, being similar except for the lack of gray overlay over non-selected parts of a given plot.

## DashboardServer

Class that initiates and loops the Bokeh server that houses a dashboard for the given plots

### \_\_init\_\_(self, basePath=None, npyPath=None, covMapDict=None, scale=None)

Initialization function that handles command line input if the script is called from the command line and handles parameters if the class is instantiated from another script.

Parameters:
* basePath(str) - The header path that is common to and precedes all input files
* npyPath(str) - The header path that is common to and precedes all of the .npy file paths
* covMapDict(dict{}) - A dictionary mapping where covariance indices are the keys and residue pairs are the values
* scale(int) - Integer that, if specified, will have the script rescale the matrix to a length equal to the scale

Return: N/A

Return Type: N/A

### returnServer(self)

Server Accessor Method

Parameters: N/A

Return: self.server - The global instance of the bokeh server

Return Type: bokeh.server.Server

### rescaleMatrix(self, npy, length)

Parameters:
* npy(2D np.array) - The matrix to be rescaled (must be a square matrix)
* length(int) - The desired length (of both axes) of the resulting rescaled matrix

Return:
* matrix - The rescaled matrix
* indexDict - Dictionary mapping (keys) indices of the unscaled matrix to the bins of the scaled matrix (values)

Return Type: 
* 2D np.array
* dict{oldIndices, scaledBins}

### partitionIndices(self, numElements, numBins, offset=0)

Helper methods that partitions the indices into bins given the total number of elements and the total number of bins to scale down to

Parameters:
* numElements(int) - The number of total elements
* numBins(int) - The desired number of bins
* offset(int) - Integer that specifies an additional difference between the first index and 0. Otherwise, the indices will start at 0.

Return: indexDict - Dictionary mapping (keys) indices (int) of the unscaled matrix to the bins (list(int)) of the scaled matrix (values)

Return Type: dict{oldIndices, scaledBins}

### serializeIndexDict(self, indexDict)

Serializes the range of each column in an ``indexDict`` and returns a dictionary with the format: Key: Column Number, Value (String): '(minIndex, maxIndex)'. ``scaledRangeDict`` differs from ``indexDict`` in that in the ``indexDict`` the values are lists of integers, while in ``scaledRangeDict``, the values are strings containing the minimum and maximum index.

Parameters:
* indexDict(dict{oldIndices, scaledBins}) - Dictionary mapping (keys) indices of the unscaled matrix to the bins of the scaled matrix (values)

Return: scaledRangeDict - Dictionary mapping (keys) indices (int) of the unscaled matrix to the binned index ranges (str) of the scaled matrix (values)

Return Type: dict{oldIndices, binIndexRange}

### bkapp(self, doc)

Plots the given data. Organizes the plots into an interactive Bokeh dashboard along with Python callbacks.

Instantiates [CovSubmatrix](https://github.com/Tachycardia/CryoEMCovariance/wiki/covSubmatrix.py) for creating covariance submatrices in Python callbacks (such as ``clickCallback()``).

Return: N/A

Return Type: N/A

The following are the Python callback functions written as part of bkapp():

#### patchMatrixValues(newMatrix, source=source)

General helper method that takes a flattened matrix (a 2D matrix that is put into a 1D array_like object in row-major format) and updates the plot to its values.

Parameters:
* newMatrix(np.array) - The flattened matrix to be displayed on the plot
* source(bokeh.models.ColumnDataSource) - The ColumnDataSource corresponding to the plot to be patched

#### sliderCallback(attr, old, new)

Changes the distance difference matrix displayed based off of the index that the slider is set to. Helper method intended to be called when the value on a slider changes.

Parameters:
* old(int) - The previous slider value
* new(int) - The current/new slider value

#### clickCallback(event)

Click callback for moving from distance difference matrices to covariance submatrices. When a click occurs when the dashboard is not in "queue mode", clickCallback() calls a covariance submatrix calculation for the covariance submatrix corresponding to the point/bin that is clicked. Conversely, when a click occurs and the dashboard is in "queue mode", the covariance submatrix corresponding to the clicked point/bin is instead added to a list/queue of covariance submatrices that will all be calculated whenever the "queue mode" ends.

Parameters:
* event(bokeh.events.Tap) - The event passed from clicking/tapping on the dashboard/plot

#### ddCallback(event)

Shows current distance difference matrix if not already shown.

Parameters:
* event(bokeh.events.ButtonClick) - The event passed from clicking the "Show Distance Difference" button

#### resetCallback(event)

Resets display to the 0th index distance difference matrix

Parameters:
* event(bokeh.events.ButtonClick) - The event passed from clicking the "Reset" button

#### forwardCallback(event)

Moves DD Index (index used to track which distance difference matrix is currently being displayed) forward by 1 and displays DD matrix

Parameters:
* event(bokeh.events.ButtonClick) - The event passed from clicking the "Forward" button

#### backwardCallback(event)

Moves DD Index (index used to track which distance difference matrix is currently being displayed) backward by 1 and displays DD matrix

Parameters:
* event(bokeh.events.ButtonClick) - The event passed from clicking the "Back" button

#### forwardQCallback(event)

Moves down the queue to display the next covariance submatrix (for Queue Display)

Parameters:
* event(bokeh.events.ButtonClick) - The event passed from clicking the "Forward" button under the Queue Display

#### backwardQCallback(event)

Moves up the queue to display the previous covariance submatrix (for Queue Display)

Parameters:
* event(bokeh.events.ButtonClick) - The event passed from clicking the "Back" button under the Queue Display

#### queueCallback(event)

Toggles "Queue Mode" for the residue pairs/ranges

Parameters:
* event(bokeh.events.ButtonClick) - The event passed from clicking the "Queue" button under the Distance Difference Matrix Display

#### zoomSelectCallback(event, matrixType="dd")

"Enhances" the selected region by taking the range of residues and redisplays the plot so it shows only this range of residues at the given resolution

Parameters:
* event(bokeh.events.SelectionGeometryEvent) - The event passed from selecting a region using the EnhanceTool
* matrixType(str) - String intended to be used to differentiate between SelectionGeometryEvents in the Distance Difference Matrix plot and in the Queue plot
