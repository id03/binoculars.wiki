This tutorial is devoted to the example how to use the GUI for visualization of reciprocal space maps. First we will continue with the dataset made in tutorial #1 (link), then we will visualize in-plane reciprocal space map (kind of 'LEED image' obtained by x-ray diffraction).

### First Part

We open the GUI python script.

    python /data/id03/inhouse/binoculars/gui.py


![](https://cloud.githubusercontent.com/assets/11394150/6598184/2532c3a2-c802-11e4-9b96-eb0ea918f1eb.png)

On the left side of the window you see the control panel with all the selection options, on the right you see the plot area. In the control panel there is a selection menu to which you can add your space files.

In **File** we can:

1. Start **New project**
2. **Open** existing **project**
3. **Save project**
4. **Import space** (hdf5 file)
5. **Export space** 

You can add spaces to a project. This project you can save and load afterwards. The project stores the filenames of the spaces that are selected. They will be loaded the moment a saved project is opened. You can start as many projects as you want, switching between them by selecting the tabs.

**Export space** exports the space with the current settings of the sliders (see below), either to hdf5 or to txt. You can choose which format to export by changing the extension in the filename. In this way you limit a space to a certain range, and you can project the space onto one or more of its axes. *Note: Even if a space is not visualised it still can be exported with the choses settings. For example a three dimensional space cannot be visualised in the plot area but can be exported with the chosen settings on the slider*

**Edit** menu is for manipulation with HKL spaces. One can **Merge** and **Subtract** two spaces. **Merge** combines all spaces selected in the selection window. First you have to enter the filename where you want to store this new space, and afterwards the new space will be added to the space selection menu. *Note: Only spaces that have identical axis labels and resolutions can be merged*. **Subtract** subtracts the space that you open with the dialog that pops up from the spaces that are selected from in the menu. *Note: Only spaces that are identical, spaces that have the identical labels, range, and the identical number of contributions can be subtracted*

As a first step, we import our CTR space file formed in previous tutorial. Note that it is possible to import more spaces at once.

![](https://cloud.githubusercontent.com/assets/11394150/6598403/c2cb5466-c803-11e4-9cf8-a01f8b474a35.png)

The most important parameters for data visualisation are:
* projection along axis - this will choose the axis (axes) along which the space will be projected.
* range sliders. With these sliders you can select the range pf the spaces that you want displayed. You can slect the range either by moving the bars on the slider ot by entering a coordinate in the edit line next to the sliders. The range applies to all spaces that are selected.*Note: You cannot simultaneously display spaces with different labels or dimensions, you can display spaces with different resolutions.*
* The **all** button resets the range sliders to the extreme values.
* The slider above the selection menu is for rescaling the color scale
* **log** tick changes the colorscale, or the y axis from lin to log. 
* **Same intensity range** tick forces the same colorscale to all ploted spaces.
* With the **stack** and **grid** radio buttons you can decide if multiple one-dimensional curves should be plotted in the same or in different graphs. 

As loaded, the reciprocal space is projected on the HK plane (through L axis) and all the L values corresponding to each HK are averaged. In other words, the space is averaged along L axis.

![](https://cloud.githubusercontent.com/assets/11394150/6598619/2c152c8e-c805-11e4-853f-d2dfdbbeb198.png)

We can change the projection to H (or K) axis. Here we can clearly see the profile of the CTR. 

![](https://cloud.githubusercontent.com/assets/11394150/6599017/8e7dac0a-c807-11e4-862d-3b8fc10a1750.png)

If we, for example, select two projection axes as H and K, the result will be an intensity profile along L direction because the space is projected on both KL and HL plane. The H and K range over which intensity values are averaged can be chosen with H and K sliders (or typed directly in the space beside the sliders).

![](https://cloud.githubusercontent.com/assets/11394150/6599124/46e303bc-c808-11e4-8f15-ed2e808175ae.png)

If needed, one can open as many spaces as wanted and visualize them together. 

![](https://cloud.githubusercontent.com/assets/11394150/6599682/78abc16a-c80b-11e4-9ebe-d725af51a726.png)
![](https://cloud.githubusercontent.com/assets/11394150/6599688/7c164f28-c80b-11e4-906e-64e2d80e5ae6.png)

We save the project in **File** -> **Save project**

### Second Part (in-plane map)

We can add a in-plane reciprocal space map (scan_854-882.hdf5) measured at L=0.3 with dL around .2 in r.l.u.. Note that in the processing, we have chosen the voxel size of L=1, therefore there is no resolution in L direction and the space is 1 voxel thick in that direction. This will limit the overal size of such maps which is acceptable given that we are only interested in the in-plane intensity distribution.

![](https://cloud.githubusercontent.com/assets/11394150/6601046/9be1cf6e-c813-11e4-99c5-6493142d8695.png)

Now, we can zoom in and read out the HK and intensity values of the map. This way we can find precisely the position of diffraction rods.

![](https://cloud.githubusercontent.com/assets/11394150/6601203/97429992-c814-11e4-9180-45ff96a72e64.png)









