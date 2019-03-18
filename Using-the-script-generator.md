# DEPRECATED

This project is deprecated for the following reasons:

- GlovePIE is dead; its web site disappeared years ago now.
- PPJoy has a long-standing issue of requiring the installation of an unsigned driver, which is a security issue in Windows.  Further, the author has abandoned the project.
- An open-source alternative to GlovePIE called [FreePIE](http://andersmalmgren.github.io/FreePIE/) is now available, although it does not support as many controllers as GlovePIE yet.
- An open-source alternative to PPJoy called [vJoy](https://sourceforge.net/projects/vjoystick/) is now available, and it is released with a signed driver.
- I have developed an alternative on Windows called [JsPie](https://github.com/deftflux/JsPie) which supports the PS3 and XBOX controllers and outputs to vJoy.
- I have also developed an alternative on Linux called [ps3pie](https://github.com/deftflux/ps3pie).

The following documentation will remain for historical purposes.


# Using the script generator

The GlovePIE scripts found here were generated using a tool also included here.  It's a simple .NET console app that takes a .json file which describes the mapping of gamepad inputs to virtual joystick and keyboard outputs, an optional .txt file to include as comments at the top of the script, and generates a corresponding .pie script.

## Setting up the generator

1. Make sure .NET Framework 4.5 is installed.
    * .NET 4.5 is included in Windows 8 and above and is installed by default.
    * .NET 4.5 requires Windows Vista or above.  If it is not already installed, download it here: http://www.microsoft.com/en-us/download/details.aspx?id=30653
2. Download the source code.
    * One way is to "clone" this Git repository.  To do so:
        1. [Download Git](https://git-scm.com/download/win) and install it if you don't have it already.
        2. Open Command Prompt.
        3. Change to a directory where you want the source code to go.  Git will automatically create a directory called "descent-glovepie" in the current directory.
        4. Type `git clone https://github.com/deftflux/descent-glovepie.git`
    * Another way is to simply download a .zip of the current version:
        1. Go to [the repo page in GitHub](https://github.com/deftflux/descent-glovepie/).
        2. You'll see a button that says "Download ZIP".  Click it.
        3. Extract the .zip to a location of your choice.  It will create a folder called "descent-glovepie-master".
3. Build the script generator.
    1. Open Command Prompt and go to the "descent-glovepie" directory.
    2. Type `build`
    3. If it worked, it will say "Build succeeded." in green letters, possibly followed by some warnings in yellow.

## Generating scripts

You can run the script generator right away to regenerate the included scripts, but you probably want to make some changes first, or make a new script.

1. Inside "descent-glovepie/src/maps" you'll find some .json and .txt files.  The .json files describe the mappings to use for that script, and the optional corresponding .txt file contains comments to include with the script.  Edit or create these files to your liking.  (See [Mapping .json definition format](https://github.com/deftflux/descent-glovepie/wiki/Mapping-.json-definition-format))
2. Open Command Prompt.
3. Go to the "descent-glovepie" directory.
4. To generate all scripts, type `generate`.
5. To generate a specific script, type `generate myscript`.  This, for instance, would look for files named "myscript.json" and "myscript.txt".
6. You can also generate multiple specific scripts like `generate script1 script2 script3`.
7. If there are any errors, they will be displayed.  Look at the beginning of the error message.  There is usually a line number indicated.  Look at that line in your .json file.

## Updating the script generator

* If you cloned the Git repo:
    1. Open Command Prompt.
    2. Go to the "descent-glovepie" directory.
    3. Type `git pull`.
    4. Note that any files you modified will not be updated.  If you see any, type `git reset`.  Note that you will lose any changes that you did not save in a different directory.
* If you downloaded a .zip, you'll just have to follow the same steps to download another .zip and extract it.  If you wrote any of your own mappings, be careful to back them up in a different directory.