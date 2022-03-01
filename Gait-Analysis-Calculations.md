Gait Analysis
---

---
**Notes:**
- This feature is only available for bottom-view rodent projects
- Currently, the Catwalk mode is only available in the latest version.
- You may find additional and more in-depth descriptions of the Calculation methods in the C# files under the `GaitAnalysis` folder of the [source code][1] .

<br>

---

<br>

### Calculating Stance and Swing

<br/>

#### CatWalk  
For each paw, the front and heel labels of each frame are used to calculate the foot midpoint of a frame *i* as follows:  

<img src="https://render.githubusercontent.com/render/math?math=mid_i = \frac{front_i + heel_i}{2}">

Then, the position difference of the midpoints per frame is calculated for each frame *i* starting from the second frame.

<img src="https://render.githubusercontent.com/render/math?math=posDif_i = \lVert (mid_i - mid_{i-1}) \rVert">

Next, the average of these position differences is calculated and multiplied with a user-adjustable `bias` variable.

<img src="https://render.githubusercontent.com/render/math?math=avgDif = \frac{\sum^{frames}_{i = 0} posDif_i} {frames} \cdot bias">

Finally, the position Difference of each frame *i* is compared to this biased average difference to determine whether this frame is in **swing** or **stance**.

- if <img src="https://render.githubusercontent.com/render/math?math=(posDif_i < avgDif)">, the paw is a stance.
- else, it is in swing.

<br/>

**Notes on the Bias Variable:** 
- By default, bias = 1
- The bias is a decimal inclusively between 0.1 and 1.9
- A lower bias value will render the determination of swing and stance more sensitive. That is, the analysis will result in more jitters as compared to a higher bias.
- A higher bias will have less jitters but may also determine most frames as stances when they are swings in reality.


<br/>

#### Treadmill

In this method, only the x-coordinate of the front label of each paw per frame is used. A general description of the steps are as follows:
1. Based on the difference in position of the label per frame, check if the x-value is increasing or decreasing. If there is a switch in the trend, then record the frame number in a list of switches.
 
2. For each segment of frames between switch i-1 and switch i, calculate the sum of slopes of the line connecting the points in frame j-1 and frame j. Each slopeSum[i-1] starting at i=1 corresponds to series of frames between switches[i-1] and switches[i]

3. Finally, if the slopeSum of a series of frames is positive, then the paw is deemed to be in swing and else it is in stance. 

<br/>

**Note:** The autocorrect feature corrects whatever this function returns (i.e. this is where autocorrect is tapping into the calculation pipeline)

<br>

---

<br>

### Calculating Millimeters per Pixel Ratio

<br>

This ratio is calculated using values inputted by the user in the Gait Settings Window, and utilized in the computation of **Stride Lengths** exclusively in the Catwalk option and **Stance Widths** in both the Catwalk and Treadmill options.


First, each of the green points' true pixel coordinates are calculated given the OnScreen Canvas and the original image's measurements. The current (x,y) values of the green points need to be converted from OnScreen coordinates to image coordinates. This can be accomplished as follows for each point $i$:

<img src="https://render.githubusercontent.com/render/math?math=pt_i = (\frac{imageWidth}{OnScreenWidth}x_i, \frac{imageHeight}{OnScreenHeight}y_i)">

Afterwards, the pixel distance between the two points is computed and compared to the user inputted millimeter distance to find the **Millimeters per Pixel Ratio**:

<img src="https://render.githubusercontent.com/render/math?math=ratio = \frac{Distance_{mm}}{|| (pt_2 - pt_1) ||}">

<br>

---

<br>

### Calculating Stance Widths

<br>

_**Note:** Calculation of Stance Widths is the same for both the Catwalk and the Treadmill features and is computed per frame._  

![](https://github.com/Be-bo/VisualGaitLab/blob/master/DevNotes/stanceWidth_diagram.png)


#### Back/Fore Stance Width  
This is the vertical distance between the midpoints of the hind and front paws. Recall that *ratio* is the **Millimeters per Pixel Ratio** calculated as explained previously.

- **HR** - Hind Right
- **HL** - Hind Left
- **FR** - Front Right
- **FL** - Front Left

<img src="https://render.githubusercontent.com/render/math?math=backStanceWidth = (mid_{HR} - mid_{HL}) \cdot ratio">
<img src="https://render.githubusercontent.com/render/math?math=frontStanceWidth = (mid_{FR} - mid_{FL}) \cdot ratio">



<br/>

#### Individual Stance Width 
**(added in v2.3)**  

Each individual stance width is the perpendicular distance away of the midpoint of each paw from its respective back or front central line. This is the line that connects the Butt to the Centre of Mass for the back paws, and the line that connects the Centre of Mass to the Nose for the front paws.

<img src="https://render.githubusercontent.com/render/math?math=centreOfMass = (midPointRight + midPointLeft) / 2">

The slope of the central lines are calculated as follows:

<img src="https://render.githubusercontent.com/render/math?math=frontCentralLine = \frac{nose_y - centreOfMass_y}{nose_x - centreOfMass_x}">
<img src="https://render.githubusercontent.com/render/math?math=backCentralLine = \frac{centreOfMass_y - butt_y}{centreOfMass_x - butt_x}">

Then, the slope of the perpendicular line is computed. This depends on which paw's midpoint is used. For the front paws, the *frontCentralLine* is used, while for the back paws, the *backCentralLine* is used.

<img src="https://render.githubusercontent.com/render/math?math=m = -(centralLine^{-1})">

Afterwards, the y-intercepts of each line (the central and the perpendicular lines) are calculated. Let *paw_i* be the midpoint of paw *i* and *A.x* is the x-coordinate of a point *A*:

<img src="https://render.githubusercontent.com/render/math?math=b_{central} = centreOfMass.y - (centralLine \times centreOfMass.x)">
<img src="https://render.githubusercontent.com/render/math?math=b_{perpendicular_i} = paw_i.y - (m \times paw_i.x)">

Next, the closest point to the paw midpoint on the central line is computed.

<img src="https://render.githubusercontent.com/render/math?math=closestPoint_i.x = \frac{b_{central} - b_{perpendicular_i}}{m - centralLine}">
<img src="https://render.githubusercontent.com/render/math?math=closestPoint_i.y = m \times closestPoint_i.x + b_{perpendicular_i}">


Finally, the euclidean distance between the closest point and the paw midpoint is multiplied by the **Millimeters per Pixel Ratio** to find the Stance Width.
<img src="https://render.githubusercontent.com/render/math?math=stanceWidth_i = || (closestPoint_i - paw_i) || \times ratio">



  [1]: https://github.com/Be-bo/VisualGaitLab/tree/master/GaitAnalysis
