# Custom Scripts

<br>

All python scripts can be executed via the **Post Analysis Tab**, added since `v2.5`.

<br>

---

<br>

### Post Analysis Tab

<br>

This tab is located at the far right position in the tab section.
Here, you can select and run any python scripts by either adding them via the bottom left button or selecting from the list of pre-existing scripts. You may run multiple scripts by dragging items from the left listbox to the right one. These scripts will be executed in order from top to bottom. You may remove a single item from this list by right clicking and selecting the **Remove** option or pressing the **Refresh** button to clear the list on the right-hand side. 

![Post Analysis Tab](https://github.com/Be-bo/VisualGaitLab/blob/master/DevNotes/post_analysis_tab.png)


Once you have selected the scripts you want to execute, press the **Run Script(s)** button. This will open a window where you can select parameters that are passed in to the python file via the command line. If the selected parameter is part of VGL's own collection of custom scripts, the **Info Box** on the left will display some information about the script and the list of required parameters. Each script is further explained in the sections below. 

![Parameter Selection Window](https://github.com/Be-bo/VisualGaitLab/blob/master/DevNotes/parameter_selection_window.png)

To add a parameter, select from one of the top three buttons on the right. **+String** will insert an editable string parameter, **+File(s)** will insert multiple files, and **+Folder(s)** will insert multiple directories. You may reorder or remove parameters using the buttons on the mid-bottom right (**∧**, **∨**, **—**). You may also double click a parameter to edit them manually.

Once all parameters are selected for each script, they will be executed one after the other. If debug is enabled, the execution will pause after the execution of each script. 


<br>

---

<br>

### Interlimb Coordination - Animal

<br>

This script uses the gait results from multiple clips (of the same test subject presumably) to compute the gait regularity index, step sequence percent, and phase coupling/interlimb coordination. First, the Footfall Onsets are calculated. These define when a paw is in stance and its order among the four paws as shown by the following two figures:

![FootFall Pattern Bar Graph](https://github.com/Be-bo/VisualGaitLab/blob/master/DevNotes/test1-footfallpatternbar-fig1.png)

![Footfall Pattern Line Graph](https://github.com/Be-bo/VisualGaitLab/blob/master/DevNotes/test1-footfallpatternline-fig2.png)

A Regularity Index is defined as the percentage of the number of normal step sequence patterns x 4/total number of paw placements.


<img src="https://render.githubusercontent.com/render/math?math=RegIndex = N_{normalStepSequencePatterns} \times \frac{4}{total Paw Placements}">

<br>

- **normal step patterns** is the total amount defined *AA*, *AB*, *CA*, *CB*, *RA*, *RB* gait patterns were used and paw placement is the **total paw placement patterns**

- recorded from **Vrinten and Hamers, 2003** https://doi.org/10.1016/s0304-3959(02)00382-2

    - **Ca:** RF-LF-RH-LH   
    - **Cb:** LF-RF-LH-RH  
    - **Aa:** RF-RH-LF-LH   
    - **Ab:** LF-RH-RF-LH
    - **Ra:** RF-LF-LH-RH
    - **Rb:** LF-RF-RH-LH

<br>

 - eg. **(AA)** RF-RH-LF-LH, **(AB)** LF-RH-RF-LH, **(CA)** RF-LF-RH-LH and **(CB)** LF-RF-LH-RH

 - Translating to **(AA)** IF-IH-CF-CH, **(AB)** CF-IH-IF-CH, **(CA)** IF-CF-IH-CH and 
   **(CB)** CF-IF-CH-IH for this script.

<br>

There are six paw combinations:

1. **Forelimbs** ( ForeIpsi + ForeContra )
2. **Hindlimbs** ( HindIpsi + HindContra )
3. **Ipsilesionals** ( ForeIpsi + HindIpsi )
4. **Contralesionals** ( ForeContra + HindContra )
5. **ContraFore-IpsiHind** ( ForeContra + HindIpsi )
6. **IpsiFore-ContraHind** ( ForeIpsi + HindContra )

The Regularity Index for the combinations of each paw is drawn to a circular histogram and density plot:

![HindLimbs Regularity Index Density Plot](https://github.com/Be-bo/VisualGaitLab/blob/master/DevNotes/test1-densityplot-Hindlimbs.png)

![HindLimbs Regularity Index Histogram](https://github.com/Be-bo/VisualGaitLab/blob/master/DevNotes/test1-histogram-Hindlimbs.png)


<br>

**AUTHORS:**
 - Original MATLAB script by *Linda Kim*
 - Python Adaptation by *Zahra Ghavasieh*

<br>

**PARAMETERS (minimum 4):**
 1. Output Folder 
 2. Animal ID (Eg. "6-OHDAM#Pre" or "SalineM#Post" etc.)
 3. Limb order for [HindIpsi, ForeIpsi, ForeContra, HindContra] as a 4-digit integer. (FrontLeft = 0, FrontRight = 1, HindLeft = 2, HindRight = 3)
 4. Gait-analyzed video folder
 5. [opt.] add as many more video clips as desired.
 
...

<br>

**EXAMPLE PARAMETERS:**
 - out_mouse
 - testID
 - 2013
 - test_data/test1
 - test_data/test2
 - test_data/test3

<br>

**PREREQUISITES:**
- Video(s) must be gait analyzed.

<br>

**NOTES:**
 - Make sure the parameters are in order.
 - For the third parameter, the first digit dictates the limb corresponding to the "HindIpsi" limb. If this is the "HindLeft" limb, then the first digit is "2". Use the same method for the remaining digits.
 - You can use the "Select Video(s)" button to efficiently select gait-analyzed videos.
 - You can run the "Group" right after by specifying "[2]/[1]-phaseval.csv" as the parameter, where [2] is the output folder and [1] is the Animal ID. For example, "out/testID-phaseval.csv".


<br>

---

<br>

### Interlimb Coordination - Group

<br>

This is the second counterpart to Interlimb Coordination Part A (Any of the other interlimb scripts). In this script, phase coupling is averaged withing one condition/group. You can take the Regularity Indices calculated in part A to compare with other outputs (possibly those in the same project) on a compass graph. This will result in six compass graphs for each paw couple.

![Hindlimbs Compass Graph](https://github.com/Be-bo/VisualGaitLab/blob/master/DevNotes/Hindlimbs.png)

<br>

**AUTHORS:**
 - Original MATLAB script by *Linda Kim*
 - Python Adaptation by *Zahra Ghavasieh*

<br>

**PARAMETERS (minimum 2):**
 1. Output Folder
 2. CSV file output from part A.
 3. [opt.] add as many more CSV file outputs from part A as desired.

    ...
    
<br>
    
**PREREQUISITES:**
- Must have acquired results from part A for one or more executions.

<br>

**NOTES:**
 - Make sure the parameters are in order.
 - You can run this script right after part A by specifying "[outputFolder]/[animalID]-phaseval.csv" as a parameter. For example, "out/testID-phaseval.csv".


<br>

---

<br>

### Interlimb Coordination - Clip

<br>

This script (similar to _InterlimbCoordAnimal_) calculates the gait regularity index, step sequence percent, and phase coupling, but only for a single video clip. All outputs are calculated identically to the _InterlimbCoordAnimal_ Script.

<br>


**AUTHORS:**
 - Original MATLAB script by Linda Kim
 - Python Adaptation by Zahra Ghavasieh

<br>

**PARAMETERS (minimum 5):**
 1. Animal ID (Eg. 6-OHDAM#Pre or SalineM#Post etc.)
 2. HindIpsi InStance Text File
 3. ForeIpsi InStance Text File
 4. ForeContra InStance Text File
 5. HindContra InStance Text File
 6. [opt.] Output Folder (optional. "out" by default)

<br>

**EXAMPLE PARAMETERS:**
 - testID
 - test_data/test2/HindLeftInStance.txt 
 - test_data/test2/FrontLeftInStance.txt 
 - test_data/test2/FrontRightInStance.txt 
 - test_data/test2/HindRightInStance.txt
 - C:/Users/Judgy/OneDrive/Desktop/output

<br>

**NOTES:**
 - Make sure the parameters are in order.
 - Output will go in the "CustomScripts/out/" folder by default if output folder isn't provided.
 - You can run either the "Group" or "JoinClips" scripts right after by specifying "[2]/[1]-phaseval.csv" as the parameter, where [2] is the output folder and [1] is the Animal ID. For example, "out/testID-phaseval.csv".


<br>

---

<br>

### Interlimb Coordination - Join Clips

<br>

Combines multiple clip results to achieve results of _interlimbCoordAnimal_.
Joins the phasevalues obtained in individual clips and plots the circular density plots per limb pair.

<br> 

**AUTHORS:**
 - Original MATLAB script by Linda Kim
 - Python Adaptation by Zahra Ghavasieh

<br> 

**PARAMETERS (minimum 2):**
 1. Output Folder
 2. CSV file output from the "Clip" script. ([ID]-phaseval.csv)
 3. [opt.] add as many more CSV file outputs from the "Clip" script as desired.
 ...

<br> 

**EXAMPLE PARAMETERS:**
 - out_testID 
 - out/test1/testID-phaseval.csv 
 - out/test2/testID-phaseval.csv 
 - out/test3/testID-phaseval.csv

<br> 

**NOTES:**
 - Make sure the parameters are in order.
 - You can run this script right after the "Clip" script by specifying "[outputFolder]/[animalID]-phaseval.csv" as a parameter. For example, "out/testID-phaseval.csv".
 