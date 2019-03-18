# DEPRECATED

This project is deprecated for the following reasons:

- GlovePIE is dead; its web site disappeared years ago now.
- PPJoy has a long-standing issue of requiring the installation of an unsigned driver, which is a security issue in Windows.  Further, the author has abandoned the project.
- An open-source alternative to GlovePIE called [FreePIE](http://andersmalmgren.github.io/FreePIE/) is now available, although it does not support as many controllers as GlovePIE yet.
- An open-source alternative to PPJoy called [vJoy](https://sourceforge.net/projects/vjoystick/) is now available, and it is released with a signed driver.
- I have developed an alternative on Windows called [JsPie](https://github.com/deftflux/JsPie) which supports the PS3 and XBOX controllers and outputs to vJoy.
- I have also developed an alternative on Linux called [ps3pie](https://github.com/deftflux/ps3pie).

The following documentation will remain for historical purposes.


# Mapping .json definition format

The GlovePIE script generator included here uses .json files to define how the gamepad inputs map to virtual joystick and keyboard outputs.  The page describes the format of this file.

JSON stands for JavaScript Object Notation, and it is a basic text format for defining data in the form of JavaScript objects.  This particular application does not use JavaScript at all, but JSON has become a popular standard for formatting data.  It was chosen because it is easy to parse, and there are many tools available to work with it.

JSON is pretty simple, but it supports string and number values as well as lists (called "arrays") and lists of name/value pairs ("objects").

## Full example

I'll start with an example of a simplified .json mapping file based on the one used for PS3 controllers, then we'll break it down piece by piece.

```json
{
    "input": "Sixaxis1",

    "shift": [
        "PS",
        "Select",
        "Start"
    ],

    "axis": {
        "LeftStickX": "PPJoy1.Analog0",
        "LeftStickY": "-PPJoy1.Analog1",
        "RightStickX": "PPJoy1.Analog2",
        "RightStickY": "PPJoy1.Analog3"
    },

    "button": {
        "Cross": {
            "normal": "Keyboard.Enter",
            "Select": "~Six",
            "PS": "~Alt-F1"
        },
        "R1": "PPJoy1.Digital0",
        "R2": "PPJoy1.Digital1",
        "PS": "~Escape"
    },

    "throttle": {
        "axis": "PPJoy1.Analog4",
        "button": "PPJoy1.Digital6",
        "forwardDigital": "L2",
        "forwardAnalog": "L2Analog",
        "reverseDigital": "L1",
        "reverseAnalog": "L1Analog",
        "analogThreshold": 0.1
    }
}
```

In JSON, most whitespace is insignificant, but the standard indentation used here helps us to see the structure.  At the top level, there are five properties: `"input"`, `"shift"`, `"axis"`, `"button"`, and `"throttle"`.  We'll consider each of these separately.

### input

```json
    "input": "Sixaxis1"
```

This simple text value tells the generator basically which gamepad you're using.  GlovePIE knows the first PS3 controller as `Sixaxis1`, so that's the value defined for this script.  Any time an input is specified anywhere in this .json mapping file, the generator will put `Sixaxis1.` in front of it.

For example, say we map something to `"R1"`; the script generator will put `Sixaxis1.R1` in the script.  So specifying this property really just lets us use shorthand for the rest of the .json file.

It is completely optional, however.  Say for some odd reason you wanted to map two different gamepads at the same time.  You could omit the `"input"` property entirely and just define mappings for `"Sixaxis1.R1"` and, say, `"XInput.RS"` freely.

### shift

```json
    "shift": [
        "PS",
        "Select",
        "Start"
    ]
```

This property defines a list of buttons that may be used as "shift" buttons, much like the shift key on a keyboard.  This allows you to, for instance, map Cross to one output normally, but have it do something else when you press PS+Cross or Select+Cross, etc.  In order for the generated script to work properly, all buttons that are used as "shift" buttons must be listed here.

In this case, PS, Select, and Start are specified as shift buttons.

This property is optional, however.  If you don't want to use shift buttons at all, you can omit it entirely, or specify an empty array like `"shift": []`.

### axis

```json
    "axis": {
        "LeftStickX": "PPJoy1.Analog0",
        "LeftStickY": "-PPJoy1.Analog1",
        "RightStickX": "PPJoy1.Analog2",
        "RightStickY": "PPJoy1.Analog3"
    }
```

This property defines the direct mappings of analog inputs to analog outputs.  The property names on the left (such as `"LeftStickX"`) specify the input from the gamepad, and the property values on the right (such as `"PPJoy1.Analog0"`) specify the output.

The axis may be inverted by putting a dash `-` before the output, such as you see in the second mapping for `"LeftStickY"`.

This property is required.  If for some reason you do not wish to make use of any analog mappings, you can specify an empty object like `"axis": {}`.

### button

```json
    "button": {
        "Cross": {
            "normal": "Keyboard.Enter",
            "Select": "~Six",
            "PS": "~Alt-F1"
        },
        "R1": "PPJoy1.Digital0",
        "R2": "PPJoy1.Digital1",
        "PS": "~Escape"
    }
```

This one is a little complicated.  It describes all the button mappings.  I think it would be useful to break it down further.

```json
        "R1": "PPJoy1.Digital0"
```

This is a simple mapping of a gamepad button to a GlovePIE output.  The button has no shift functions and always maps to this output.  So in this case, `Sixaxis1.R1` maps to `PPJoy1.Digital0`, the first virtual joystick button.

```json
        "Cross": {
            "normal": "Keyboard.Enter",
            "Select": "~Six",
            "PS": "~Alt-F1"
        }
```

This is what I call a complex mapping.  Here, the Cross button has a different meaning depending on what other buttons are pressed with it.  The `"normal"` mapping defines what the Cross button normally does if none of the buttons specified here are pressed.  The `"Select"` and "`PS`" properties specify what to do when Select+Cross and PS+Cross are pressed, respectively.

```json
            "Select": "~Six"
```

Here is a special kind of output indicated by beginning the string with a tilde `~`.  This indicates that it's not a simple mapping to a virtual joystick button or keyboard key, but rather it's a keyboard macro.  In this case, the six key is pressed and released.  It is not held down until the gamepad button is released.

This is different from, for instance, the normal mapping of Cross to `"Keyboard.Enter"`.  In that case, the enter key is held down for the whole duration.  This allows Cross to be used not only for menu navigation, but also to assign a game function in Descent by assigning the enter key.

```json
            "PS": "~Alt-F1"
```

This is also a keyboard macro, but a more complicated one.  It will hold down Alt, press F1, and release Alt, thus performing an Alt-F1 keystroke.  The keys specified should match properties of the GlovePIE `Keyboard`.  You can specify as many keys as you want to be pressed together by separating them with a dash `-`.  For instance, you could do `"~Ctrl-Alt-Shift-F1"` if you wanted to.

It's not shown here, but you can also do a sequence of keystrokes by separating them with a space.  For instance, `"~F4 M A R K E R Enter"` would press F4, type the word "marker" and press enter.  Key combinations take precedence over key sequences.  So, for instance, `"~Alt-F3 Enter"` would press Alt-F3 followed by Enter rather than holding down Alt while F3 and Enter are pressed.

## throttle

```json
    "throttle": {
        "axis": "PPJoy1.Analog4",
        "button": "PPJoy1.Digital6",
        "forwardDigital": "L2",
        "forwardAnalog": "L2Analog",
        "reverseDigital": "L1",
        "reverseAnalog": "L1Analog"
    }
```

This is a special mapping that I use for the throttle, although you could use it for other things too.  It allows you to map two analog buttons to a virtual joystick axis, where one button moves in one direction on the axis, and the other button moves in the other direction.  Also, optionally, you can map a virtual joystick button to be pressed when both gamepad buttons are pressed.  This is useful, because it would normally never make sense to move in opposite directions at the same time, so this action is available to be mapped in the game.  I use this, for instance, for afterburner.  Thus if I'm moving forward already by pressing L2, I just press L1 at the same time to activate the afterburner.  Or, I can release L2 and press L1 to go in reverse.

The way the script is generated, if both buttons are pressed, only the forward button will be used for the analog axis output.  In the case of afterburner, it doesn't matter, but if you choose to assign it some other function, it's worth noting.

One or both of the gamepad button inputs may be digital, and the script will work.  However, it's only really useful to do it this way if at least one is analog.  For instance, if you're using the XBOX controller, the lower triggers are analog, but the upper shoulder buttons are digital.  If you used one analog trigger and one digital shoulder button, at least you'd have analog control in one of the directions.

```json
        "axis": "PPJoy1.Analog4"
```

This property specifies the analog output to use in GlovePIE.  In this case, Analog4 on the virtual joystick is used.

```json
        "button": "PPJoy1.Digital6"
```

This property specifies the digital output to activate when both gamepad buttons are pressed.  In this case, Digital6 on the virtual joystick is used.  This property is optional, however.  If you're not using that function, you can omit it.

```json
        "forwardDigital": "L2",
        "forwardAnalog": "L2Analog"
```

These specify the digital and analog inputs to use to control the forward direction.  You must specify one of these.  For instance, if using a digital button, you would omit `"forwardAnalog"`, or if there is no corresponding digital input, you would omit `"forwardDigital"`.

Specifying the corresponding digital input for an analog button, as you see in this example, is useful for the script to be able to tell whether one or both buttons are pressed.  If it is omitted, then it will test the value of the analog input to see if it is beyond a certain threshold (more on that later).

```json
        "reverseDigital": "L1",
        "reverseAnalog": "L1Analog"
```

These have the same meaning as their forward counterparts except these specify the inputs for the reverse direction.  See the comments above.

```json
        "analogThreshold": 0.1
```

This optional property specifies the threshold beyond which an analog-only button will be considered pressed for the purposes of determining whether one or both buttons is pressed.  It must be a value between 0 and 1, where 0 is not pressed at all, and 1 is fully pressed.  The value can be 0, but it cannot be 1.  The threshold is exclusive, so if 0 is specified, then 0 will be considered not pressed, and any value greater than zero, pressed.

It should be a small number, since the analog button input will be ignored unless it is beyond the threshold, but it should not be so small that false positives will be detected, depending on the gamepad used.  The default value is 0.1 if none is specified.

If a digital input is specified for the button, then the analog threshold value supplied is ignored.