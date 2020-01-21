The xf86-input-wacom driver exposes a number of properties that may be used to monitor or modify its operation. These properties are used by tools like `xsetwacom` and the GNOME Control Center, and may be used by other applications as well. It is even possible to interact with these properties through shell scripts with the help of the [`xinput`](https://gitlab.freedesktop.org/xorg/app/xinput) utility.

# Properties by Function

## Tablet Identification
| Property Name | Type | R/W | Description |
|---------------|------|-----|-------------|
| Device Node | Atom | Read-only | <p>Path to the event device node which this X device reads from.<p><p>This may be used, for example, to link individual X devices back into a single logical device that the user interacts with. It can also be used as a starting point to query other tools and libraries for additional device information.</p> |
| Device Product ID | Int32[2] | Read-only | <p>Vendor and Product ID for device.</p><p>Returns a pair of integers which contain VID:PID information. E.g. `[0x056A, 0x00F8]` for a Cintiq 24HD touch.<p> |


## Tool Identification
| Property Name | Type | R/W | Description |
|---------------|------|-----|-------------|
| Wacom Serial IDs | Int32[5] | Read-only | <p>Serial number and tool type for pen currently and previously in prox.</p><p>Format of the values is `[$TABLET_PID, $PREV_SERIAL, $PREV_TYPE, $CUR_SERIAL, $CUR_TYPE]`. Comparing the previous and current IDs can be used to determine if the user has switched between pens. Not all tablet models are capable of retrieving tool serial and type information, and in such case generic values will be used instead.</p> |
| Wacom Tool Type | Atom | Read-only | <p>General class of tool represented by this device.</p><p>Possible values: `STYLUS`, `ERASER`, `PAD`, `CURSOR`, `TOUCH`</p> |

# Tool Mapping
| Property Name | Type | R/W | Description |
|---------------|------|-----|-------------|
| Coordinate Transformation Matrix | Float[9] | Read-Write | <p>Restrict the pointer to a single monitor, window, or arbitrary region of the desktop.<p><p>This is a 9-element affine transformation matrix in row-major order which operates in normalized desktop space. The default value `[1, 0, 0, 0, 1, 0, 0, 0, 1]` is the identity transform and leaves the tablet mapped to the entire desktop. Detailed information on how to adjust this property can be found in the [Dual and Multi-Monitor Set Up](Dual-and-Multi-Monitor-Set-Up#coordinate-transformation-matrix) article.<p> |
| Wacom Tablet Area | Int32[4] | Read-Write | <p>Restrict the tablet's active area to a portion of the surface.</p><p>This property defines the active area of the tablet in tablet space with `[$LEFT, $TOP, $RIGHT, $BOTTOM]` coordinates. Setting the value to `[-1, -1, -1, -1]` will trigger the driver to reset the area if it had been changed (after which, the property can be read to discover the full area). The area may be adjusted for several reasons: to facilitate a "match-aspect-ratio" function, to use a limited portion of the tablet for ergonomic reasons, or for calibration of a display tablet.</p><p>It is important to note that the default `$LEFT` and `$TOP` coordinate **may** not be zero! Many display tablets are physically larger than the LCD assembly and have their active area reduced slightly by default to provide optimal tracking near the display edges.</p> |
| Wacom Rotation | Int8 | Read-Write | <p>Logically rotate the tablet coordinates.</p><p>Valid values are `0` (no rotation), `1` (rotate counter-clockwise), `2` (rotate clockwise), and `3` (rotate 180-degrees). If the user rotates a tablet e.g. clockwise, this value should be set to `2` to match. Note that some programs may leave this property unchanged and modify the `Coordinate Transformation Matrix` to achieve a similar result.</p> |

## Tool Feel
| Property Name | Type | R/W | Description |
|---------------|------|-----|-------------|
| Wacom Pressurecurve | Int8[4] | Read-Write | Defines how hard or soft the pen feels |
| Wacom Proximity Threshold | Int8 | Read-Write | Defines the distance at which the tool can move the cursor |
| Wacom Pressure Threshold | Int8 | Read-Write | Defines the minimum pressure needed to trigger a click |
| Wacom Sample and Suppress | Int8[2] | Read-Write | Define data noise reduction parameters |

## Button Actions
| Property Name | Type | R/W | Description |
|---------------|------|-----|-------------|
| Wacom Button Actions | Atom[] | Read-Only | Look-up table mapping button number to action property |
| Wacom button action <N> | Int32[] | Read-Write | List of encoded actions to perform on button press |

## Pointer Acceleration
| Property Name | Type | R/W | Description |
|---------------|------|-----|-------------|
| Device Accel Profile | Int8 | Read-Write |
| Device Accel Constant Deceleration | Float | Read-Write |
| Device Accel Adaptive Deceleration | Float | Read-Write |
| Device Accel Velocity Scaling | Float | Read-Write |


## Gestures
| Property Name | Type | R/W | Description |
|---------------|------|-----|-------------|
| Wacom Hover Click | Int8 | Read-Write | Set whether side-switch clicks require an accompanying tap |
| Wacom Enable Touch Gesture | Int8 | Read-Write | Swap between driver-provided and desktop-provided gestures |
| Wacom Touch Gesture Parameters | Int8[3] | Read-Write | Driver-provided gesture settings |
| Wacom Panscroll Threshold | Int32 | Read-Write | Adjust distance pen must move for panscroll gesture to trigger |

# Misc.
| Property Name | Type | R/W | Description |
|---------------|------|-----|-------------|
| Device Enabled | Int8 | Read-Write | Completely enable or disable a device |
| Wacom Enable Touch | Int8 | Read-Write | Disable touch input, or see if it is disabled by hardware |
| Wacom Pressure Recalibration | Int8 | Read-Write | Adjust how worn-out pens are treated |
| Wacom Debug Levels | Int8[2] | Read-Write | Adjust the amount and type of logging produced by the driver |
| Wacom Serial ID binding | Int32 | Read-Write | <p>Bind the use of this device to a single pen.</p><p>Writing a serial number to this property will cause the driver to ignore events from pens that have a different serial number. The default value of `0` allows all pens to work with the device.</p> |