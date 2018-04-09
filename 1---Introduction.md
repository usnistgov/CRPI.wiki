# Introduction: The NIST ISD Collaborative Robot Programming Interface

Originally based on the Canonical Robot Command Language (CRCL), the NIST ISD Collabora-tive Robot Programming Interface (CRPI) is intended to provide an architecture to support the me-trology of collaborative robot performance by means of commanding a myriad of robot platforms simultaneously with a singular command structure.  The CRPI was developed to be an instantia-tion of the conceptualized model of the CRCL, and is subject to expansion, as real-world applica-tions require additional functionality.  Current development of the CRPI is focused on enabling and supporting application-driven multi-robot coordination and collaboration.

All functions provide an enumerated return type upon evaluation of the commanded action.  This return type specifies when an action has been executed successfully or when there is an error.  The return values are as follows:

| Return Value | Description |
|--------------|-------------|
| 0:Success | The commanded function has been executed successfully.  In terms of motion commands, the functions will return “success” when the robot is at or near (within tolerance) the specified configuration. |
| 1:Failure | The commanded function has been executed but resulted in a failure.  Failures include collisions during motion commands, missing parts during object scans, or illegal options for configuration changes (e.g., setting length units to “de-gree,” or setting tolerance values that the robot cannot achieve). | 
| 2:Reject | The robot rejected the commanded function prior to attempting execution.  Re-jections may include situations such as the robot being sent a motion command outside of the robot’s work volume, or being commanded to open its gripper when no gripper is attached. |
|3:Running | The robot is still executing a previously issued command.  If the robot supports returning such a value, it may be used to assess whether the robot is currently capable of accepting any new commands, or may be used to identify erroneous functional states as the robot may be waiting for some event to occur. |

The coordinate frame for all Cartesian motion commands is that of the robot’s base.  In multiple robot systems, there may be multiple bases.  When it is necessary for the robots to communicate with one another for coordinated motions, they must be aware of where in space those bases are relative to their own bases.  These origins may not be accurately known.  It is therefore suggested that all Cartesian coordinates be given in reference to a common, known world space coordinate frame.  Individual robots will know their origins relative to this world coordinate frame for local trajectory planning.
