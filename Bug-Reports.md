## Bug Reports

<br>

---

<br>

### Installation Hang
- **Fixed as of 2.5.2**

VisualGaitLab has been using a deprecated versions of Miniconda3 and DeepLabCut for a long time. This has led to recent installation issues where the program is frozen in its installation state. After the _v2.5.2_ patch, the installation proceeds as intended, and has a new debugging during installation feature. If you are experiencing issues with installation, make sure that Miniconda is installing properly. If upon trying to activate conda in the debugger window you see a _"failed to create process"_ line, then you may need to try to change the Miniconda installation folder to a path that does not contain any spaces. The rest of the installation procedure will continue smoothly afterwards.




<br>

---

<br>

### Incorrect Label Extractions
- **Fixed as of v2.4**

As a result of reordering the body parts during project creation in *v2.2*, the Gait Analysis incorrectly extracted the labels from the analyzed videos. For instance, the coordinations for the Nose label were read as the RightMidpoint label or similarly. These labels were ordered as follows for before and after the update in *v2.2* :

<br>

| Before        | After         |
|:---------------:|:---------------:|
| MidPointRight | Nose          |
| MidPointLeft  | Butt          |
| Butt          | FrontRight1   |
| Nose          | FrontRight2   |
| FrontRight2   | FrontLeft1    |
| FrontRight1   | FrontLeft2    |
| FrontLeft2    | HindRight1    |
| FrontLeft1    | HindRight2    |
| HindRight2    | HindLeft1     |
| HindRight1    | HindLeft2     |
| HindLeft2     | MidPointLeft  |
| HindLeft1     | MidPointRight |

<br>

This bug only applies to projects created after the **v2.2** update for which can be fixed by updating to the **v2.4** version and following these steps:

1. Navigate to the `analyzed-videos` folder in your project.
2. Delete any `gaitsavedstate` folders in each of the video folders.
3. Rerun **Gait Analysis** in VGL.

<br>

**NOTE:** Any adjustments to the stance and swing graph will not be saved if the `gaitsavedstate` folder is removed.


<br>

---

<br>

### Stride Length & Stance Width Errors
- **Fixed as of v2.2**

This was a result of a typo in the calculation of the **Millimeters per Pixel Ratio** as it was used in the computation of Stride Lengths in the Free-run/Catwalk, and Stance Widths in both the Catwalk and Treadmill options of Gait Analysis.  
This resulted in an error of approximately 80% when comparing expected (manually measured) and actual (VGL calculated) Stride Lengths and Stance Widths.  

The Ratio is calculated using values extracted from the user in the Gait Settings Window prior to Gait Analysis:

<img src="https://render.githubusercontent.com/render/math?math=ratio = \frac{Distance_{mm}}{|| pt_1, pt_2 ||}">

With Each point *pt_i* representing a green dot used to measure a pixel distance in the Gait Settings Window.

<img src="https://render.githubusercontent.com/render/math?math=pt_i = (\frac{imageWidth}{OnScreenWidth} x_i , \frac{imageHeight}{OnScreenHeight} y_i)">

_(Please check the **Gait Analysis Calculations Wiki Page** for a more in-depth explanation of these computations)_

However, there was a typo in these calculations which incorrectly computed the value of the x-coordinates of the green points:

<img src="https://render.githubusercontent.com/render/math?math=pt_i' = (\frac{imageWidth}{OnScreenHeight} x_i , \frac{imageHeight}{OnScreenHeight} y_i)">

The **OnScreenHeight** was used instead of **OnScreenWidth**. Causing the values which used the **Millimeters per Pixel Ratio** in their calculations to have an approximate amount of:

<img src="https://render.githubusercontent.com/render/math?math=True Value \approx Incorrectly Calculated Value \cdot \frac{OnScreenWidth}{OnScreenHeight}">

- **SOLUTION:** Typo was corrected, however videos analyzed with an older version of VGL will still show incorrect stride lengths and stance widths. To  adjust these values, click on the **Adjust Settings** button in the Gait Analysis Window and inputting the needed figures.

- **NOTE:** This operation will not undo any corrections previously made. It will only adjust the **Millimeters per Pixel Ratio** and recalculate the correspondent values.

<br>

---

<br>

### Sawtooth Jitters
- **Fixed as of v2.1**

Initial Gait Analysis of Free-run/Catwalk Videos produced too many switches between stance and swing, otherwise known as "sawtooth jitters". This was caused by a sensitivity in discerning stances and swings using a **bias** variable as described in the **Gait Analysis Calculations Wiki Page**. 

- **SOLUTION:** To decrease these jitters and the sensitivity to changes in paw velocity, the bias was increased from 0.25 to 1 and can be further adjusted manually by the user as of VGL v2.1.  

- **NOTE:** Manually changing the bias will undo any previous corrections made to the charts. 

<br>

---

<br>

### Dark Video Thumbnail
- **Fixed as of v2.0**

Creating the thumbnail is a separate operation internally, it doesn't impact the analysis.

<br>

---

<br>

### Black Video in cropping Window
- **Fixed as of v1.3**

Cropping/editing has been moved to the Video Prep Window which is shown when importing both analysis and training videos.

---

