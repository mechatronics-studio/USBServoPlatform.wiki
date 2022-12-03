A number of specific programmatic structures are used within the firmware. These are described in this section.

### **Motion Queue**

The motion queue is an instance of a thread data transfer queue built in the RP2040 C SDK. The motion queue is used by core0 to transmit the recieved desired position/velocity data to core1.

Each item in the motion queue is a single 32-bit value. The number of items in the motion queue is hardcoded in the firmware and is set in the default trunk to 1000.

### **RAM Variables**

RAM Variables are initialized from hard coded values and correspond to USB Motion Device parameters that change the device operation during runtime.

All parameters are owned by core0 and are freely accessible and modifiable by host commands.

Changing most of these values will temporarily halt motion control. While some paramters ouright disable control or modify the control method, other parameters are utilized by core1 in high speed loops and their arbitrary modification by core0 could result in memory access races. When core0 recieves a host command to modify a paramter used by core1, the core0 copy is modified and core0 makes a request to core1 to modify its internal copy. At this point, core1 stops executing its high speed loops, copies the modified parameter to its internal copy, and resumes its high speed loops.

*servo_update_interval_us*- The number of microseconds between updates of the main servo loop. (default $1000$)

*desired_state_update_interval_multiplier*- Describes the number of main servo loops that occur before updating the desired position/velocity from the motion queue. (default $1$)

*control_mode*- An enumerated value that describes which control mode to use. (default $1$)

*servo_enable*- Describes whether to enable the servo loop. $1$ for true, $0$ for false. (default $0$)

*proportional_gain*- Up to 3 significant digits

*derivative_gain*

*integral_gain*

*simulated_servo_enable*

gear_ratio

simulated_servo_update_interval_dms

simulated_source_voltage

simulated_servo_torque_constant_mNm_per_ampere

simulated_servo_winding_resistance_ohms

simulated_servo_counts_per_revolution

simulated_servo_inertia_kg_m^2

measure_motor_power_supply_voltage

static_motor_power_supply_voltage

### **Flash Variables**

At the moment, the only flash variable is the device name which is a string up to 25 characters (including spaces). The device name is stored at the back end of the flash chip.

As it is written to flash, this variable persists during a reset. This variable is independent of firmware updates. If the flash is empty, the firmware will default the device name to "GENERIC USB MOTION DEVICE". The name can be used by the host to identify the USB Motion Device and assign different behaviors. For example a device named "ROBOT LEFT LEG" likely has a different sequence of commanded positions than "ROBOT RIGHT ARM".

Flash Variables are loaded into RAM at startup. Flash variables can be modified by an appropriate call from the host. Flash variables should not be changed frequently as flash has a limited number of write cycles (typically a few tens of thousands) before degredation.



