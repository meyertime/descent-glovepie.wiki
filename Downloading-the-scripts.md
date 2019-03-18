# DEPRECATED

This project is deprecated for the following reasons:

- GlovePIE is dead; its web site disappeared years ago now.
- PPJoy has a long-standing issue of requiring the installation of an unsigned driver, which is a security issue in Windows.  Further, the author has abandoned the project.
- An open-source alternative to GlovePIE called [FreePIE](http://andersmalmgren.github.io/FreePIE/) is now available, although it does not support as many controllers as GlovePIE yet.
- An open-source alternative to PPJoy called [vJoy](https://sourceforge.net/projects/vjoystick/) is now available, and it is released with a signed driver.
- I have developed an alternative on Windows called [JsPie](https://github.com/deftflux/JsPie) which supports the PS3 and XBOX controllers and outputs to vJoy.
- I have also developed an alternative on Linux called [ps3pie](https://github.com/deftflux/ps3pie).

The following documentation will remain for historical purposes.


# Downloading the scripts

Download the most recent version by doing a right-click, "save as":
* [helper.pie](https://github.com/deftflux/descent-glovepie/raw/master/dist/helper.pie)
* [ps3.pie](https://github.com/deftflux/descent-glovepie/raw/master/dist/ps3.pie)
* [xbox.pie](https://github.com/deftflux/descent-glovepie/raw/master/dist/xbox.pie)
* [xbox-du-default.pie](https://github.com/deftflux/descent-glovepie/raw/master/dist/xbox-du-default.pie) - Default D:U control layout

Or, if you're savvy with Git:

1. Clone this repo (https://github.com/deftflux/descent-glovepie.git)
2. Find the scripts under the `/dist` folder.
3. Do a `git pull` to update to the latest version.

## Next steps

* [Setting up GlovePIE](https://github.com/deftflux/descent-glovepie/wiki/Setting-up-GlovePIE)
* [Using the PS3 controller](https://github.com/deftflux/descent-glovepie/wiki/Using-the-PS3-controller)
* [Using the XBOX controller](https://github.com/deftflux/descent-glovepie/wiki/Using-the-XBOX-controller)