A number of non-standard data structures are used throughout the CRPI library to facilitate the exchange and interpretation of data.  These data structures are described presently:

### 2.1 robotAxes
Data structure that captures the current or desired axis values for a robotic platform.

|**Members**| |
|-------|------|
|axis | An array of double-precision floating point values denoting current or de-sired axis values |
|axes | specifying the size of the array, axis. |

### 2.2 IO
Data structure that encapsulates the digital and analog input and output values from the robot’s controller.

|**Members**| |
|-------|------|
|axis | An array of double-precision floating point values denoting current or de-sired axis values |
|axes | specifying the size of the array, axis. |

### 2.3 robotPose
Data structure that captures the current or desired Cartesian pose for a robotic platform.

|**Members**| |
|-------|------|
|x | Cartesian X axis value |
|y | Cartesian Y axis value |
|z | Cartesian Z axis value|
|xrot | Rotation around the Cartesian X axis  |
|yrot | Rotation around the Cartesian Y axis  |
|zrot | Rotation around the Cartesian Z axis  |
|status | |
|turns | |