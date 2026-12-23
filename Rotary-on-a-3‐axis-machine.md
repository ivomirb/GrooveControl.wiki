*(This is a placeholder for an upcoming feature in v1.2.0)*

If your machine only has 3 axes - X, Y and Z, you can still connect a rotary module to it by reusing either X or Y.

Using Y for this purpose is more common, which assumes the rotary axis is aligned with X. This configuration will be used in the text below. Swap X and Y if your rotary axis aligns with Y.

> **Note:** Since you will be losing the Y axis, you will not be able to do indexed machining (3+1). At the end of the day you still have only 3 axes. They are now X, Z and A.

### Physical Preparation

* Mount the rotary to the table, aligning it with the X axis
* Jog the Y axis to align it with the rotation axis
* Turn off the power to the machine
* Disconnect the Y cable from the controller. If you have two Y axes (Y1 and Y2), disconnect both of them
* Connect the rotary to the Y output of the controller. If you have separate Y1 and Y2 outputs, use either of them
* Turn on the power

If you have a belt-driven machine with weak motors you will need to find a way to mechanically lock the Y axis. You don't want it moving during operation.

### Settings

Open the Groove Control settings. In the **Jog Safety** section make sure **Emulate XYZ soft limits** is unchecked. It only works if the machine is homed, and you can't do that with the Y axis disconnected.

Then go to the **Rotary** tab.

![screenshot](https://github.com/ivomirb/GrooveControl/blob/master/docs/rotary-settings.png)

1. Check **Enable Rotary Controls**
2. Choose the rotary orientation (In our example it is **Along the X Axis**)
3. Check **Connect Rotary to Y Motor**

Since now the Y axis behaves like a rotary axis, you need to adjust the Grbl settings for rotary use.

1. Before you begin, save your existing Grbl settings to a file using the **Backup Settings** button

2. Disable soft limits (setting `$20`). With the Y axis disconnected, you won't be able to home the machine so the soft limits will be wrong. It's best to disable them

3. Set `$101`: Steps per mm. This is the most important setting. In the rotary case it represents steps per degree. Set it according to the rotary documentation. If you've already checked the **Connect Rotary to Y Motor** checkbox, the step calculator for setting $101 will work in rotary mode<br>
  ![screenshot](https://github.com/ivomirb/GrooveControl/blob/master/docs/rotary-steps.png)

4. Set `$111` and `$121`: Maximum speed and maximum acceleration. Set them according to the rotary documentation

5. You can leave setting `$131` (maximum travel) as is. It doesn't matter because the soft limits are disabled

(If using the X axis instead of Y, the settings to adjust will be `$100`, `$110` and `$120`).

Now use the jog buttons to see if X, Z and A move correctly. Most importantly, rotate A 360 degrees to see if it indeed makes a full turn. If not, adjust setting `$101`. If the A axis turns in the wrong direction, invert the Y axis direction in setting `$3`.

### Operation

The **Connect Rotary to Y Motor** option will disable the Y axis in the user interface and will add a new A axis.

![screenshot](https://github.com/ivomirb/GrooveControl/blob/master/docs/rotary-controls.png)

Under the hood Groove Control will ignore Y values in commands and will rename A coordinates to Y coordinates. For example `G0 X10 Y20 A180` will become `G0 X10 Y180`.

> **Note:** This substation only works for programs that use millimeter units. Make sure you use a postprocessor for millimeters.

You are now ready to run your rotary program.

### Undo

To go back to XYZ mode

* Turn off power
* Disconnect rotary
* Reconnect Y motors
* Turn on power
* Restore the original Grbl settings from the backup file
