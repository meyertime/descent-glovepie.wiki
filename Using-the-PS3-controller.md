# DEPRECATED

This project is deprecated for the following reasons:

- GlovePIE is dead; its web site disappeared years ago now.
- PPJoy has a long-standing issue of requiring the installation of an unsigned driver, which is a security issue in Windows.  Further, the author has abandoned the project.
- An open-source alternative to GlovePIE called [FreePIE](http://andersmalmgren.github.io/FreePIE/) is now available, although it does not support as many controllers as GlovePIE yet.
- An open-source alternative to PPJoy called [vJoy](https://sourceforge.net/projects/vjoystick/) is now available, and it is released with a signed driver.
- I have developed an alternative on Windows called [JsPie](https://github.com/deftflux/JsPie) which supports the PS3 and XBOX controllers and outputs to vJoy.
- I have also developed an alternative on Linux called [ps3pie](https://github.com/deftflux/ps3pie).

The following documentation will remain for historical purposes.


# Using the PS3 controller

## Prerequisites

* Install GlovePIE and PPJoy.  (See [Setting up GlovePIE](https://github.com/deftflux/descent-glovepie/wiki/Setting-up-GlovePIE))
* Download ps3.pie.  (See [Downloading the scripts](https://github.com/deftflux/descent-glovepie/wiki/Downloading-the-scripts))

## Initial setup

1. Download libusb-win32
    * GlovePIE requires libusb-win32 in order to communicate with the PS3 controller.
    * Project home page: http://sourceforge.net/projects/libusb-win32/
    * Direct download page: [libusb-win32-bin-1.2.6.0.zip](http://sourceforge.net/projects/libusb-win32/files/libusb-win32-releases/1.2.6.0/libusb-win32-bin-1.2.6.0.zip/download)
    * Extract the .zip file to a convenient location.
2. Unplug your PS3 console to prevent the controller from trying to pair with the console during this process.
3. Make sure the PS3 controller is off when you begin.
4. Select which USB port you will use for your PS3 controller.  You will need to use the same port each time.
5. Plug in your PS3 controller to the USB port you selected.  Allow time for Windows to install the default drivers.
6. Install libusb-win32 for the PS3 controller.
    1. Run `libusb-win32-bin-1.2.6.0/bin/inf-wizard.exe`
    2. Click "Next".
    3. You should see a device listed with the description "PLAYSTATION(R)3 Controller".  Select it and click "Next".
    4. On the next page, leave everything the way it is and click "Next".
    5. It will prompt you where to save an .inf file.  Save it somewhere (it doesn't matter where).
    6. Click "Install Now...".
    7. It should say "Installation successful".  Click "OK".
7. At this point, you can run GlovePIE.  If it is already running, close it and re-open it.
8. Open the PS3 script for GlovePIE and run it.  (See [Downloading the scripts](https://github.com/deftflux/descent-glovepie/wiki/Downloading-the-scripts) if you haven't already downloaded them.)
9. You should see the LEDs on the PS3 controller stop blinking and indicate that it is controller 1 now.
10. Press the PS button on the PS3 controller.  This activates the controller; no other functions will work until you do.
11. You're done!

## Play it again

Once it is set up, it's a little simpler to start it up again.  Follow these steps:

1. Make sure that the PS3 controller is off when you begin.
2. Plug in the PS3 controller to the USB port you used when you set it up.
3. Open GlovePIE, open the script, and run it.
4. The LEDs on the PS3 controller should now indicate controller 1.
5. Press the PS button on the PS3 controller.  You're now good to go.
6. Note that if your PS3 console is plugged in, the controller will pair with it wirelessly as soon as you disconnect the USB cable and turn on the console if it is not already turned on.  It will then be impossible to use the PS3 controller with your PC until you turn off the PS3 console.

## Next steps

* [Configuring Descent](https://github.com/deftflux/descent-glovepie/wiki/Configuring-Descent)