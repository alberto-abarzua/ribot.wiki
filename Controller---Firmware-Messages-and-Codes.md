To communicate between the arm and the firmware, a message structure has been created to simplify parsing, message generation, and manipulation.

Messages follow the structure:

- (char) Operation + (int32) Operation Code + (int32) Argument Length + (float*) Arguments (floats).

By convention, to easily determine the direction of a message, either Controller→Arm or Arm→Controller, the following is observed:

- Controller→Arm: Odd operation code
- Arm→Controller: Even operation code

# Code `S` - Status

- **S1:**
    - Code sent by the arm to inform about its status (angles and length of the message queue)
    - angles + move_queue_size + homed
- **S3:**
    - Message sent by the controller to initiate a health check
- **S4:**
    - Response to the health check (response to S3)
- **S5:**
    - GET: is_homed
- **S6:**
    - RESPONSE: is_homed

# Code `M` - Move

- **M1:**
    - Code to set the angles of the arm, its arguments contain all the expected angle values for the arm
- **M3:**
    - Home all joints
- **M5:**
    - Home a certain joint
    - args: joint_idx

# Code `C` - Config

- **C1:**
    - Set Homing direction
    - args: joint_idx, homing_direction
- **C3:**
    - Get Homing direction
    - args: joint_idx
- **C5:**
    - Set Speed Rads/s
    - args: joint_idx, speed
- **C7:**
    - Get speed Rads/s
- **C9:**
    - SET: steps_per_revolution_motor_axis
- **C11:**
    - GET: steps_per_revolution_motor_axis
- **C13:**
    - SET:  conversion_rate_axis_joint
- **C15:**
    - GET: convertion_rate_axis_joint
- **C17:**
    - SET: Homing offset rads
- **C19:**
    - GET: Homing offset rads
