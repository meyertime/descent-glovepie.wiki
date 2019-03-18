# DEPRECATED

This project is deprecated for the following reasons:

- GlovePIE is dead; its web site disappeared years ago now.
- PPJoy has a long-standing issue of requiring the installation of an unsigned driver, which is a security issue in Windows.  Further, the author has abandoned the project.
- An open-source alternative to GlovePIE called [FreePIE](http://andersmalmgren.github.io/FreePIE/) is now available, although it does not support as many controllers as GlovePIE yet.
- An open-source alternative to PPJoy called [vJoy](https://sourceforge.net/projects/vjoystick/) is now available, and it is released with a signed driver.
- I have developed an alternative on Windows called [JsPie](https://github.com/deftflux/JsPie) which supports the PS3 and XBOX controllers and outputs to vJoy.
- I have also developed an alternative on Linux called [ps3pie](https://github.com/deftflux/ps3pie).

The following documentation will remain for historical purposes.


# Configuring Descent

The instructions here apply generally to all scripts.  The scripts themselves have comments at the top which indicate how the various controls map to the virtual joystick or keyboard.  You'll need to refer to those comments for the specific script that you're using.  You can view these online by going [here](https://github.com/deftflux/descent-glovepie/tree/master/dist) and selecting the script.

1. If the gamepad you are using is already supported by Descent, such as the XBOX controller, then this may interfere with performing the control assignments in the game.  To avoid this, open the [helper.pie](https://github.com/deftflux/descent-glovepie/raw/master/dist/helper.pie) script in GlovePIE and start it at this time.
2. Start Descent.
3. Make sure Options -> Controls -> Use Joystick is checked.
4. Go to Options -> Controls -> Customize Keyboard.
5. Delete all keyboard assignments except for Automap (TAB).
6. Use the keyboard section to assign the buttons that are mapped to keyboard keys.
    * You'll find these listed under "Keyboard Mappings" in the script itself.
    * If you are using helper.pie, assign them using the keyboard.
7. Go to Options -> Controls -> Customize Joystick.
8. Delete all current joystick assignments.
9. Assign the controls that map to joystick axes.
    * You'll find these listed under "Joystick Axis Mappings" in the script itself.
    * If you are using helper.pie, type Alt-1, Alt-2, etc. to assign axis 1, axis 2, etc.
    * If you use the suggested assignments, there is no need to invert any axis.  Start with none inverted; only invert if you find from playing that they need to be.
10. Assign the controls that map to joystick buttons.
    * You'll find these listed under "Joystick Button Mappings" in the script itself.
    * If you are using helper.pie, type Ctrl-1, Ctrl-2, etc. to assign button 1, button 2, etc.
11. There is no need to assign anything for the "Keyboard Macros" listed in the script itself.
12. If you were using helper.pie to assist with the assignments, exit Descent, stop the helper.pie script, load your controller script, start it, and restart Descent.
13. Prepare for Descent...