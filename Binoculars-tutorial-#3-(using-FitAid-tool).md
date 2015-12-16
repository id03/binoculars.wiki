The third part of the turorial shows the use of FitAid tool to correctly obtain structure factors in standard Surface X-ray Diffraction (SXRD) experiment. In this procedure we integrate the intensities in HK plane at different L's along the diffraction rod. The scientific basis of the procedure is described in detail in [Drnec et al., J. Appl. Cryst., 47 (2014), 365-377](http://scripts.iucr.org/cgi-bin/paper?S1600576713032342).

The example dataset used in the three tutorial can be found [here](https://github.com/id03/BINoculars-binaries)

We take a rod reconstructed in the [first part of the tutorial ](https://github.com/id03/binoculars/wiki/Binoculars-tutorial-%231-%28process-images%29) as an example. The only difference is that we processed reciprocal space maps for stationary scan (scan_820-820.hdf5) and for a set of rocking scans (scan_821-839.hdf5) separately, in order to show how to work with multiple scans at once.

The first step is to open the FitAid tool. It can be found in the scripts folder.
    
    binoculars-fitaid.py

Only a blank window with **File** menu item is visible.

![](https://cloud.githubusercontent.com/assets/11394150/6640026/05b2b14c-c995-11e4-875e-8480ab6d6dfb.png)

In the file menu, there is:

1. **New project** - make new project
2. **Open project** - open existing project
3. **Import space** - imports processed reciprocal space maps. This only works for three dimensional spaces so far.

The next step is to make a new project,

![](https://cloud.githubusercontent.com/assets/11394150/6640399/59020562-c997-11e4-8b78-39e248aba9b1.png)

and import the two spaces, one for each rod.

![](https://cloud.githubusercontent.com/assets/11394150/6640414/7b63eef4-c997-11e4-9928-18e46c737c43.png)

In order to visualize properly the projections in HK plane at different L's, we need to set the projection **axis** as L and increase the resolution **res**.

![](https://cloud.githubusercontent.com/assets/11394150/6640663/2ab95d52-c999-11e4-9c65-09931242fb55.png)

The resolution, **res**, parameter is very important and gives the range of L values which will be averaged during the HK projection calculations. Smaller value will give better L resolution in the final integrated curve, but there is a danger that some of the HK voxels will not have any intensity assigned and needs to be interpolated. This due to the fact that the resolution of the original scan might not have been sufficient and not every voxel in reciprocal space map has assigned some value (more in [Drnec et al., J. Appl. Cryst., 47 (2014), 365-377](http://scripts.iucr.org/cgi-bin/paper?S1600576713032342)). An easy fix is to increase the **res** parameter or rely on the interpolation. If the **res** parameter is below the smallest voxel size in the reciprocal space map, the HK projections are not shown and error is output in the console.

If we are properly set, the HK projection (slice) at the lowest L is shown in the Fit tab. By sliding the slider below the window with the file names, we can go through the slices at different L values. The HK projection at L=1.72 is shown in the following image. The diffraction rod (reflection) is clearly visible at H = 0 and K = -1.

![](https://cloud.githubusercontent.com/assets/11394150/6641266/10e5bf2a-c99d-11e4-91e9-3262454704be.png)

The structure factor for each L can be determined by integrating the intensity of reflection in the slice. The FitAid determines the structure factors three different ways:

1. By fitting the reflection with the function chosen in the **dropdown list below the slider** (**Fit tab**). The fitting is also used for the determination of the center of the reflection.
2. By interpolating the slice in the selected ROI and then integrating within the ROI with proper background subtraction (**Integrate tab**).
3. By integrating within the selected ROI without the interpolation (**Integrate tab**).

Usually, the first step is to try to fit the data with the selected function. If this step is omitted, then the peak tracker, which depends on the center of the reflection determined by the fits, is not going to work. To fit the data, we simply press the **fit all** (fits all the rods which are selected by ticking the box on the left of the scan name), **fit rod** (fits only the selected rod highlited in blue) or **fit slice** (fits only one slice which is displayed in **Fit tab**. In this case, the **fit all** was pressed.

![](https://cloud.githubusercontent.com/assets/11394150/6641722/e8aba1ca-c99f-11e4-83cf-fb3f85615589.png)

When the slider is moved, the resulting fit is shown alongside the original slice. 

![](https://cloud.githubusercontent.com/assets/11394150/6641789/4d31ac20-c9a0-11e4-9187-9e5d49fa1060.png)

*Note: in the scan_821-839 some of the slices are blank. This is due to the fact that the reflections were not measured in those parts of the rod.*

The next step is to perform the integration of the reflections on each slice. This is done in the **Integrate tab**. Here we can primarily choose the Region of Interest (ROI) for integration. This is done by changing the values in the **roi size** boxes. Left is vertical, right is horizontal. The background can be selected in the  **background round roi** boxes. When the **peak tracker** tick box is selected, the center of the ROI is taken form the fits obtained in previous step. However, sometimes the fit fails and the peak tracking is not working correctly. In this case the center of the ROI is selected by unticking the **peak tracker** tick box and clicking on the slice in the position of desired center of the ROI. Selecting the center in one slice selects the same center for all other slices within the same rod. Different rods can have different ROI centers.

![](https://cloud.githubusercontent.com/assets/11394150/6642238/785ee02c-c9a3-11e4-946e-ae7fcc1f83a9.png)

The background selection is important and it is a crucial part for obtaining correct structure factors. Three values are calculated for establishing the structure factors. 

1. **sf** (structure factor): all voxels with no value are interpolated with a [scipy interpolate function](http://docs.scipy.org/doc/scipy-0.14.0/reference/generated/scipy.interpolate.griddata.html). Then, the sum is taken over all the values in the area indicated by the ROI. The background is calculated by taking the sum of all the values of selected background regions, corrected by the number of voxels.  sf = sqrt(roi - #roi / #bkg * bkg)
2. **nisf** (no interpolation structure factor: the same calculation is performed as the **sf** except that it omits the interpolation of the empty voxels.
3. **fitsf**: is the same calculation as with sf except that instead of the raw data, the result from the fit is used to do the calculation. It is numerically integrating the result of the fit and subtracting the background as selected by the ROI and the background regions.

It is also a good idea to check for few L values if the reflections are within the ROI and don't spill to the background.

Now we can start the integration process. Press the **int all** (fits all the rods which are selected by ticking the box on the left of the scan name), **int rod** (fits only the selected rod highlighted in blue) or **int slice** (fits only one slice which is displayed in **Integrate tab**. In this case, the **int all** was pressed. 

![](https://cloud.githubusercontent.com/assets/11394150/6642698/f46e8ae8-c9a6-11e4-86df-0258d74fba61.png)

When the slider is moved, the resulting interpolation is shown alongside the original slice in the **Integrate tab**.

![](https://cloud.githubusercontent.com/assets/11394150/6642741/60f52046-c9a7-11e4-82af-95edba6d18d9.png)

The last step is to plot the resulting structure factors. This is done in the **plot tab**.

![](https://cloud.githubusercontent.com/assets/11394150/6643589/a5bb8ca0-c9ad-11e4-9a15-6eb914e1753b.png).

There are many counters to be plotted and most of them are related to the fitting parameters. The most important ones are **sf** (structure factor after interpolation), **nisf** (structure factor before interpolation), **fitsf** (structure factor from fit) and **I** (intensity). For the **sf** value, the two scans are almost identical beside the low L values. For the stationary scan (scan_820-820), the low L values are mainly affected by the incorrect interpolation and are quite off. For the rocking scans, the reciprocal space is much better sampled at low L and the structure factor there is more reliable. This is best seen when the slices for these two scans are compared at low L values. Also **nisf** and **fitsf** are overlapping with the **sf** values which is a good check for the accuracy of the integration. If those three values are wildly different, one needs to do careful analysis of the slices to understand where is the problem.

The counters related to the fit are:

1. **loc** the number behind **loc** represents the coordinate number. This is the location of the peak of the fit.
2. **guessloc** is the value that is calculated from the results of the fit. It is a polynomial fit of degree two weighed by the variance of the fit of the **loc** values. **guessloc** is used as input for a new round of fitting. This is also the value used by the peaktracker in the integration widget. **guessloc** can be modified by clicking on the peak in the integration widget.
3. **gamma** are the related to the width of the peak
4. **slope** is the slope for a linear background with **offset** as offset.
5. **th** is the angle of the two axes if the polar lorentzian fit function used.
6. all the **var** counters represent the variance of the corresponding fit parameters as calculated from the covariance returned by the [fitting algorithm](http://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.leastsq.html).

The structure factors can be exported with the **export curve** button to a simple, two column, ASCII file.

The \*.fit file is saved automatically after each change so there is no need to save it (and there is therefore no save item in **File** menu).


    
