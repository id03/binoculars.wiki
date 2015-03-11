This tutorial is devoted to the example how to use the GUI for visualization of reciprocal space maps. First we will continue with the dataset made in tutorial #1 (link), then we will visualize in-plane reciprocal space map (kind of 'LEED image' obtained by x-ray diffraction).

### First Part

We open the GUI python script.

    python /data/id03/inhouse/binoculars/gui.py


![](https://cloud.githubusercontent.com/assets/11394150/6598184/2532c3a2-c802-11e4-9b96-eb0ea918f1eb.png)

In **File** we can:
1. Start **New project**
2. **Open** existing **project**
3. **Save project**
4. **Import space** (hdf5 file)
5. **Export space** (generates ASCII text file with the values of the current projection)

**Edit** menu is for manipulation with HKL spaces. One can **Merge** and **Subtract** two spaces. _But I'm not sure about that, never used it._

So as a first step, we import our CTR space file formed in previous tutorial. Note that it is possible to import more spaces at once.

![](https://cloud.githubusercontent.com/assets/11394150/6598403/c2cb5466-c803-11e4-9cf8-a01f8b474a35.png)

The most important parameters for space manipulations are:
* projection along axis - this will choose the axis (axes) to which the space will be projected.
* the range sliders. The All button rescale the space to the original values.
The slider below the **save image** button (saves png image of the space) is for rescaling the color scale, the **log** tick changes the colorscale from lin to log. **Same intensity range** tick forces the same colorscale to all ploted spaces. _(Not sure what stack and grid does)_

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









