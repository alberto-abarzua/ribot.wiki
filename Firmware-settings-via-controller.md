These settings, defined within the context of the Settings Enum, are vital for the optimal operation of each joint in the robotic arm. Each parameter plays a distinct role in dictating the behavior and movement of the joints. For instance, `HOMING_DIRECTION` determines the direction for homing, while `SPEED_RAD_PER_S` sets the speed at which the joint moves, measured in radians per second. The number of steps per revolution for each motor axis is defined by `STEPS_PER_REV_MOTOR_AXIS`. The `CONVERSION_RATE_AXIS_JOINTS` is the conversion rate from the motor axis to the joint angle, and HOMING_OFFSET_RADS establishes the homing offset for each joint in radians.

These settings are not hardcoded, but rather, they are configured and set into the firmware via the controller. This configuration is performed through the delivery of specific configuration messages, offering a high degree of customization and control over the performance of the robotic arm. Such flexibility is crucial in a wide array of applications, where the requirements and environmental conditions can differ significantly.

| Title                        | Description                                                                                           |
| ---------------------------- | ----------------------------------------------------------------------------------------------------- |
| `HOMING_DIRECTION`             | Specifies the direction for homing for each joint. (1 is clockwise, -1 is counterclockwise)           |
| `SPEED_RAD_PER_S`              | Defines the speed for each joint. (Value in radians per second)                                       |
| `STEPS_PER_REV_MOTOR_AXIS`     | Represents the number of steps per revolution for each motor axis per motor in each joint.           |
| `CONVERSION_RATE_AXIS_JOINTS`  | The conversion rate from motor axis to joint angle for each joint.                                   |
| `HOMING_OFFSET_RADS`           | The offset used for homing for each joint. (Value in radians)                                         |
