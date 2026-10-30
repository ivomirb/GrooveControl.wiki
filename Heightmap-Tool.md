The **Heightmap Tool** helps with milling on a curved or uneven surface. It uses a probe to measure the height of the surface at multiple points and then applies that information to modify the G-code.

This is useful for example when engraving a PCB where the depth of cut is critical to producing accurate results.

https://github.com/user-attachments/assets/85695aba-1d5c-45d9-bdf9-e4de8156ee64

## The Process

The heightmap tool is initially hidden to stay out of the way. You can activate it from the **Wizards & Tools** menu. This will add a new **Heightmap** button to the 3D view. You only need to do this once.

The process of using the heightmap tool normally goes like this.

You create a G-code program that works on a flat surface.
> **Important:** Set the Z origin at the top of the material when you generate the G-code.

Place your material on the machine and establish the X and Y origin.

Then you determine the dimensions of the area that will be part of the heightmap. Click on **Heightmap Settings** *(see explanation of all settings in the next section)*. You can click on the **Auto Size** button to fill in the dimensions based on the size of the G-code.

Install the probe. If the material is metal, it is easiest to just use the endmill as a probe. Connect one electrode to the material and the other to the endmill. For non-conductive materials, you need a touch probe that detects mechanical contact.

Make sure all probe wires are free to move around the entire surface.

When everything is set up, jog the machine to the anchor location and click on **Generate Heightmap**.

The probe will measure the height at the anchor location and then move from point to point to sample the entire grid.

Once complete, the heightmap wireframe will show up in the 3D view.

You can save the heightmap for later use, or load a previously created one. The file format is a regular CSV text file. You can look at it in a text editor or Excel to see and adjust the height values.

Once you are happy with the heightmap, click on the **Apply Heightmap** command. The G-code will be modified to follow the surface of the heightmap.

Examine the final result before running it. Use the **View** button to toggle the visibility of the heightmap, the grid, and other graphical elements that get in the way. Use the **Simulate** button to preview the toolpath.

![Heightmap wireframe](https://github.com/ivomirb/GrooveControl/blob/master/docs/heightmap.png)

Install the cutting tool in case it is different than the one used as a probe. Go to the anchor point and measure the Z height using your preferred method (Z probe, a piece of paper, whatever you usually do).

Finally, run the job.

In case the cut involves multiple G-code files, just load them one at a time and apply the heightmap to each before running it.

> **Note:** The first few times you use this tool pay close attention to the cut and be ready to abort if something goes wrong.

<br>

## Settings Reference

<br>

![Heightmap settings](https://github.com/ivomirb/GrooveControl/blob/master/docs/heightmap-settings.png)
 
### Grid Dimensions
This section determines the locations of the points that will be sampled. All values are in the work coordinate system.

* **Start** - defines the front left corner of the sample area

* **Size** defines the X and Y dimensions of the sample area

* **Auto Size** - click the button to compute the Start and Size values based on the currently loaded job

* **Probe Point Count** - how many points to have on the X and Y axis. X and Y don’t need to be the same number, or even proportionally similar to the dimensions. Use more points in the dimension that is expected to be more curvy

* **Anchor Point** - defines a point where the base Z value will be measured. It doesn’t have to be inside the grid area. It has to be the same spot where later the tool will be zeroed.

> **Note:** If heightmap data already exists, changing any of the settings in the **Grid Dimensions** section will clear it.

### Z Probe Settings
This section controls the probing process.

* **Seek** - how far down the probe will travel to attempt to contact the surface

* **Feed** - how fast the probe will travel. Slower speed produces more accurate result. Too fast speed can damage the probe or the material

* **Retract** - how far the probe will retract before moving to the next point. This should be larger than the curvature of the surface to avoid collisions

* **Horizontal Move** - how fast the probe will move between points. If you are certain that the retract distance is large enough to clear all obstacles, then this can be as fast as the machine’s rapid speed. If a collision is probable, keep the speed lower. The process will be aborted if the probe encounters a contact during the horizontal move

### Toolpath Settings
This section control how the G-code will be processed when applying the heightmap data. The process needs to split arcs and long linear moves into small segments that will follow the surface. Smaller segments will be more accurate, but will produce longer G-code.

* **Min Segment Length** - this is the minimum length, beyond which a segment will not be further subdivided

* **Z Threshold** - how accurately the toolpath should follow the surface

* **Arc Threshold** - when arcs are converted to series of linear moves, this controls how closely the lines will resemble the arc

* **Apply To Rapids** - if this is checked, the rapid moves (the G0 commands) will also be subdivided to follow the surface. It should not be needed unless the surface is very uneven and the clearance height is very low

* **Preserve Original Lines** - if this is checked, the original G-code commands will remain in the program as commented lines. This will enable the "Revert G-code changes" feature. Generally keep it on, unless you are dealing with a very large and complex G-code

> **Note:** The settings from the **Grid Dimensions** and **Z Probe Settings** sections are saved in the heightmap file. The settings in the **Toolpath Settings** section are saved globally and will apply to all future heightmaps.
