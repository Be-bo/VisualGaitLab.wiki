## Common Errors

<br>

### Import Error: 'Tables'
This error will happen during any of DLC's operations (eg. labeling, training, etc.).
1.	Run the Anaconda prompt using administrative privileges
2.	Type and enter the following in order: 
  ```
  conda activate dlc-windowsGPU
  conda install pytables
  pip install tables
  ```
3.	For testing, type and enter the following:
  ```
  ipython
  import tables
  ```
 
If there are no error messages after importing the tables module, the problem has been resolved. 
Otherwise, you might get this error:
``` 
ImportError: DLL load failed: The specified module could not be found.
``` 
 
If this is the case, install the snappy module in the same anaconda prompt window (solution found on [stackoverflow][1]):
4.	Quit the ipython program by typing:       `quit`
5.	Then install snappy:
  ```
  conda install snappy
  ```
6.	Test using ipython and import tables as in step *3*.

[1]: https://stackoverflow.com/questions/63022939/having-trouble-loading-tables-in-a-conda-environment-after-an-apparently-sucessf

<br>

### Failed to Create Process
This error may happen while trying to activate Conda either during installation or while performing DeepLabCut functions in VGL. This is simply due to Miniconda being installed in a folder whose path contains spaces; for example, "C:/Program Files (x86)/...".

To resolve this issue: 

1. Please locate and remove the Miniconda3 folder that was installed with VGL. (This is usually in the "C:/Program Files (x86)/VisualGaitLab/" directory)
2. Make sure you have version of v2.5.2 or above and launch VisualGaitLab to trigger the installation.
3. Upon reaching the Miniconda Directory Selection Dialogue, please choose a new folder that doesn't contain any spaces in its path and continue the installation as usual. Please turn on the installation debugger to make sure Miniconda is installed properly.
4. Finally, open the "settings.txt" file in the "C:/Program Files (x86)/VisualGaitLab/" directory and make sure the miniconda folder is set to the new directory in which you installed Miniconda.

<br>

### File Does not Exist Error
If you have moved the project folder to another directory, make sure to update the project path in the .yaml file:
1. Open the .yaml file 
2. change the "project_path" to changed project directory path