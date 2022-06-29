## VGL Versions

---



### V2.5 `[latest]`
- Released on March 1, 2022 ([GitHub Link][7])
- Updates:
    - A new "Post Analysis" Tab was added.
    - You can add your own python scripts or choose from the existing list to perform further analysis on gait exported data.
    - The Interlimb Coordination Script was added to the Custom Scripts List. The specifics of this script can be found in the **Custom Scripts Wiki Page**.



<br>

### V2.4 `[stable]`
- Released on October 16th, 2021 ([GitHub Link][6])
- Updates:
    - You can specify a custom project path
- Bug Report Summary: 
    - Changing the order of body parts in v2.2 produced some bugs in reading in data from analyzed videos for gait analysis.
    - Incorrect coordinate were set for most of the body parts.
    - These values can be corrected by simply removing the **gaitsavedstate** folder in each of the **analyzed-videos** video folders and recalculating gait analysis.
    - Please check the **Bug Reports Wiki Page** for a thorough error analysis.


<br>

### V2.3
- Released on June 17th, 2021 ([GitHub Link][5])
- Updates:
    - New Calculation for individual stance widths added as a row in Gait Analysis
- Notes:
    - The Old stance widths are the y-distance between the back/fore paws. These were left in as a comparison to new measurements.
    - The New stance widths are the y-distance between each paw and its corresponding central line. This is the line between the centre of gravity and the butt for the back paws, and the line between the centre of gravity and the nose for the front paws.
    - Check the **Gait Analysis Calculations Wiki Page** for a detailed explanation of these calculations.


<br>

### V2.2 
- Released on May 31st, 2021 ([GitHub Link][2])
- Updates:
    - Millimeters per Pixel Ratio Corrected 
    - Adjust Settings Button added to Gait Analysis Window
- Bug Report Summary: 
    - The Millimeters per Pixel Ratio was a value used in the computation of Stride Lengths in the Catwalk and Stance Widths in both the Catwalk and Treadmill options. 
    - A typo in the calculation of this ratio resulted in an error of approximately 80%.
    - These values can be corrected without erasing any previous corrections by pressing the **Adjust Settings** Button and inputting the correct values.
    - Please check the **Bug Reports Wiki Page** for a thorough error analysis.


<br>

### V2.1
- Released on April 1st, 2021 ([GitHub Link][3])
- Updates:
    - Analyze Multiple Videos feature
    - Adding Multiple Videos feature
    - Bias Adjustment for Catwalk/Free-Run Gait Analysis (Improvement of swing and stance detection)
- Bug Report Summary:
    - Initial Gait Analysis of Videos produced too many switches between stance and swing, otherwise known as "sawtooth jitters".
    - To decrease these jitters, the bias was increased from 0.25 to 1 and can now be manually adjusted by the user. However, this will undo any previous corrections.
    - Please check the **Bug Reports Wiki Page** for a thorough error analysis, and the **Gait Analysis Calculations Wiki Page** for an indepth explanation of the bias in calculating stances and swings.


<br>

### V2.0 
- Released on Sep 18th, 2020 ([GitHub Link][4])
- Updates:
    - The Catwalk option has been disabled to go through further testing.
    - Video Thumbnail is no longer black or grey.
    - The Treadmill option has been extensively tested and is now deemed stable.


<br>

### V1.3
- Released on Jul 30th, 2020
- No official release available (GitHub Commit bec7feb)
- Updates:
    - VGL informs user when they run out of memory instead of misbehaving or loading infinitely.
    - Cropping/editing has been moved to the Video Prep window which is shown when importing both analysis & training videos.
    - Video is no longer black in the cropping window.


<br>

### V1.2
- Released on July 2nd 2020
- No official release available (GitHub Commit 6827192)
- Updates:
    - Catwalk/Free-run feature added to Gait Analysis
    - Small changes and bug fixes


<br>

### V1.0
- Released on June 11th 2020
- No official release available (GitHub Commit e861733)
- First commit on GitHub


  [1]: https://github.com/Be-bo/VisualGaitLab
  [2]: https://github.com/Be-bo/VisualGaitLab/releases/tag/v2.2
  [3]: https://github.com/Be-bo/VisualGaitLab/releases/tag/v2.1
  [4]: https://github.com/Be-bo/VisualGaitLab/releases/tag/v2.0
  [5]: https://github.com/Be-bo/VisualGaitLab/releases/tag/v2.3
  [6]: https://github.com/Be-bo/VisualGaitLab/releases/tag/v2.4 
  [7]: https://github.com/Be-bo/VisualGaitLab/releases/tag/v2.5 