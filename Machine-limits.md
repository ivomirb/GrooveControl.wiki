Groove Control has a sophisticated algorithm for determining the machine limits. It aims to support a wide variety of controllers.

The limits are used for providing a safe jogging experience, for the menu items that go to the ends of the work area, and to draw a box in the viewport.

### Grbl

For plain Grbl firmware, the algorithm first looks at the OPT string for the letter Z. It indicates the "Homing force origin" option.

If Z is found, it means that the machine zero is the position at the end of the homing sequence. Then it determines the homing corner from setting **$23** and the work area size from settings **$130 .. $133**. For example if the homing for the X axis is on the left, and **$130=100**, then the valid machine coordinates are from **0 to 100**. If the homing is on the right, then the valid range is from **-100 to 0**.

If Z is not found, it indicates a classic Grbl mode where all coordinates are negative, regardless of the homing location. The algorithm will calculate the work area using settings **$130 .. $133**. It assumes that the limit switch in the homing corner cannot be safely reached and will limit the jogging to 1mm always from the switch. For example if the homing for the X axis is on the left, and **$130=100**, then the machine coordinates are from **-100 to 0** but the valid jogging range is **-99 to 0**. If the homing is on the right, then the coordinates are still from **-100 to 0**, but the valid jogging range **-100 to -1**.

### GrblHAL

For GrblHAL the same rules as Grbl initially apply, but there are a few extra settings that are considered.

If the Z option is not found, and manual homing is enabled (bit 5 in settings **$22**), then the algorithm will determine which axes are manually homed. This is done by looking at settings **$44 .. $49** to see which axes are not part of any homing cycle. If an axis is manually homed, it is assumed to use the full range of travel (**-100 to 0** in our example). Otherwise the jog will reduce the valid range by 1mm on the side that has the homing switch as it does for plain Grbl.

### FluidNC

FluidNC follows the same rules as Grbl as if the Z option is present. By default the homing side is considered to be the zero coordinate, and the other is offset by the machine dimensions in either positive or negative direction.

The algorithm then looks for the **mpos_mm** setting for each axis. For example **axes.X.homing.mpos_mm**. If the setting is found, the coordinate range is offset by that value. This allows the zero for each axis to be set independently. It could be anywhere in the middle of the machine, or even outside.
