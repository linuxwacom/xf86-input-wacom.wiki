This document is a guide for adjusting the display settings (e.g. brightness, color temperature, and colorspace) on newer Cintiq devices which do not have on-screen controls. Adjusting display settings may be required to match the monitor to your environment or as a preliminary step of the [[color calibration]] process.


# Software

## ddcutil

We suggest the use of "[ddcutil](https://www.ddcutil.com/)" to change display settings on the command-line. This tool is well maintained and supports several different display communication protocols. Please see its [installation instructions](https://www.ddcutil.com/install/) if the tool is not available from your distribution's repositories. We further recommend reviewing the [ddcutil documentation](https://www.ddcutil.com/#topics) for information not covered in the Walkthrough below.

Other software may also available (e.g. "ddccontrol"), but we have not evaluated their use or found them to be lacking compared to ddcutil.


### Configuration Tweaks

Before using the ddcutil command for the first time, a pair of configuration tweaks are recommended. Without these tweaks, you may need to manually load the i2c-dev driver and/or run the ddcutil with "sudo".

~~~
# Automatically load the i2c-dev driver on boot
echo 'i2c-dev' | sudo tee /etc/modprobe.d/i2c.conf

# Allow members of the 'video' group to communicate with the monitor
echo 'SUBSYSTEM=="i2c-dev", SUBSYSTEMS=="drm", GROUP="video", MODE="0660"' | sudo tee /etc/udev/rules.d/10-ddc.rules
~~~


### Walkthrough

On your first use of ddcutil, you will likely want to use its `detect` command to find the available displays. This will provide you with the necessary information to select a display in later commands, if you have a multi-monitor setup.

In the example below, you can see two monitors are detected: my laptop's internal display and my Cintiq Pro 32. When I run ddcutil later to get or set values, I can refer to the display in any of several ways. I can use the display (`--display=<number>`) or bus (`--bus=<busnum>`) arguments, but these may change if displays are added or removed. A more reliable option is to refer to a particular display by its manufacturer, model, and/or serial. You'll notice that in later commands I use all three (`--mfg=WAC --model=CintiqPro32PT --sn=7KQS0H1000016`), but this is not strictly necessary -- any one or two of those would also work.

~~~
$ ddcutil detect

Invalid display
   I2C bus:             /dev/i2c-4
   EDID synopsis:
      Mfg id:           LEN
      Model:            Unspecified
      Serial number:    Unspecified
      Manufacture year: 2018
      EDID version:     1.4
   DDC communication failed

Display 1
   I2C bus:             /dev/i2c-5
   EDID synopsis:
      Mfg id:           WAC
      Model:            CintiqPro32PT
      Serial number:    7KQS0H1000016
      Manufacture year: 2017
      EDID version:     1.4
   VCP version:         2.2
~~~

Once you have identified the display that you want to communicate with, you can use the `getvcp` command to read one or more settings. We can get a list of all settings in one go with the `ALL` argument, or the value of a single setting with its hex code (e.g. `0x10` for display brightness).

In the below we ask for the current value of all color-related commands. We can see that the display is currently at 75% brightness and has a color temperature of 6500K.

~~~
$ ddcutil --mfg=WAC --model=CintiqPro32PT --sn=7KQS0H1000016 getvcp COLOR

VCP code 0x0b (Color temperature increment   ): 100 degree(s) Kelvin
VCP code 0x0c (Color temperature request     ): 3000 + 35 * (feature 0B color temp increment) degree(s) Kelvin
VCP code 0x10 (Brightness                    ): current value =    75, max value =   100
VCP code 0x12 (Contrast                      ): current value =    50, max value =   100
VCP code 0x14 (Select color preset           ): Setting: 6500 K (0x05)
VCP code 0x16 (Video gain: Red               ): current value =   128, max value =   255
VCP code 0x18 (Video gain: Green             ): current value =   126, max value =   255
VCP code 0x1a (Video gain: Blue              ): current value =   126, max value =   255
VCP code 0x59 (6 axis saturation: Red        ): current value =    50, max value =   100
VCP code 0x5a (6 axis saturation: Yellow     ): current value =    50, max value =   100
VCP code 0x5b (6 axis saturation: Green      ): current value =    50, max value =   100
VCP code 0x5c (6 axis saturation: Cyan       ): current value =    50, max value =   100
VCP code 0x5d (6 axis saturation: Blue       ): current value =    50, max value =   100
VCP code 0x5e (6 axis saturation: Magenta    ): current value =    50, max value =   100
VCP code 0x6c (Video black level: Red        ): current value =    80, max value =   100
VCP code 0x6e (Video black level: Green      ): current value =    80, max value =   100
VCP code 0x70 (Video black level: Blue       ): current value =    80, max value =   100
VCP code 0x72 (Gamma                         ): 0x0016 - Invalid sl value. sl=0x16, sh=0x00
VCP code 0x8a (Color Saturation              ): current value =    50, max value =   100
VCP code 0x90 (Hue                           ): current value =    50, max value =   100
VCP code 0x9b (6 axis hue control: Red       ): current value =    50, max value =   100
VCP code 0x9c (6 axis hue control: Yellow    ): current value =    50, max value =   100
VCP code 0x9d (6 axis hue control: Green     ): current value =    50, max value =   100
VCP code 0x9e (6 axis hue control: Cyan      ): current value =    50, max value =   100
VCP code 0x9f (6 axis hue control: Blue      ): current value =    50, max value =   100
VCP code 0xa0 (6 axis hue control: Magenta   ): current value =    50, max value =   100
~~~

To change a setting, we can use the `setvcp` command along with the hexadecmial VCP code of the item. For instance, to change the brightness, we would use code 0x10. The desired value (e.g. 50) is given as the final argument.

~~~
$ ddcutil --mfg=WAC --model=CintiqPro32PT --sn=7KQS0H1000016 setvcp 0x10 50
~~~

Some values are a little more difficult to change. For instance, changing the color temperature preset can be done by changing VCP code 0x14. The value to provide isn't the color temperature, however. Instead, it is a value from 1 - 13 that indicates which preset the monitor should use. Possible values are:

1. sRGB
2. Display Native
3. 4000K
4. 5000K
5. 6500K
6. 7500K
7. 8200K
8. 9300K
9. 10000K
10. 11500K
11. User 1
12. User 2
13. User 3

To set the display to 5000K, for instance, we would use the following command:

~~~
$ ddcutil --mfg=WAC --model=CintiqPro32PT --sn=7KQS0H1000016 setvcp 0x14 4
~~~

Not all values may be supported by your monitor, however. For instance, trying to set the color temperature on this Cintiq to 8200K results in the following:

~~~
$ ddcutil --mfg=WAC --model=CintiqPro32PT --sn=7KQS0H1000016 setvcp 0x14 7

Verification failed for feature 14

$ ddcutil --mfg=WAC --model=CintiqPro32PT --sn=7KQS0H1000016 getvcp 0x14

VCP code 0x14 (Select color preset           ): Setting: 5000 K (0x04)
~~~

Fine-tuned control of the color temperature may be possible for some monitors by changing to one of the three user presets and then modifying VCP code 0x0C. The resulting temperature will be equal to this value set times the value in code 0x0B plus 3000K. For instance, we can see that the value in code 0x0B is 100 degrees Kelvin for this monitor, so to request 5500K we can try to set code 0x0C to 25 since `(25 * 100 +_3000 = 5500)`.

~~~
$ ddcutil --mfg=WAC --model=CintiqPro32PT --sn=7KQS0H1000016 setvcp 0x14 11

$ ddcutil --mfg=WAC --model=CintiqPro32PT --sn=7KQS0H1000016 setvcp 0x0C 25

Verification failed for feature 0c

$ ddcutil --mfg=WAC --model=CintiqPro32PT --sn=7KQS0H1000016 getvcp 0x14

VCP code 0x14 (Select color preset           ): Setting: 7500 K (0x06)

$ ddcutil --mfg=WAC --model=CintiqPro32PT --sn=7KQS0H1000016 getvcp 0x0C

VCP code 0x0c (Color temperature request     ): 3000 + 20 * (feature 0B color temp increment) degree(s) Kelvin
~~~

Here we can see that the monitor will not let us set the temperature to this value. It has has even changed its preset to 7500K for some reason. We can change back to the user preset and try again with another value, however.


## ddc-ftdi.py

Some Cintiq displays include an FTDI usb-to-serial converter that allows access to the same DDC data as the I2C interface. Communicating through this interface does not require the "i2c-dev" kernel driver to be loaded, but does still require special permissions (or the use of "sudo") on the `/dev/ttyUSB<n>` device. A prototype Python script is available at https://gist.github.com/jigpu/e05b17e24a60825c6f3bf59fe9638736.