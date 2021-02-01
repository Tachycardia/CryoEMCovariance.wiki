## EnhanceTool(Tool)

Class the imports TypeScript code for a custom tool: EnhanceTool.
This tool lets the user create a rectangular selection area that specifies a range of residue pairs to be displayed at a higher resolution. (In other words, it takes the range of residues and redisplays the plot so it shows only this range of residues at the given resolution. In this way, it "enhances" the region.)

## DashboardServer

Class that initiates and loops the Bokeh server that houses a dashboard for the given plots

### \_\_init\_\_(self, basePath=None, npyPath=None, covMapDict=None, scale=None)

Initialization function that handles command line input if the script is called from the command line and handles parameters if the class is instantiated from another script.

Parameters:
* basePath(str) - The header path that is common to and precedes all input files
* npyPath(str) - The header path that is common to and precedes all of the .npy file paths
* covMapDict(dict{}) - 

