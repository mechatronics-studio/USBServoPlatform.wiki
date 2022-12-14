Core1 does not directly interface with the USB Serial Port and therefore cannot be directly addressed or commanded by the host. Instead, the host interacts with Core0 which then sends instructions to Core1 via a set of spinlocked queues. Core1 responds back to Core0 via a similar set of queues.

* Desired State Variable Queue- Used to transfer desired states from Core0 to Core1. 

* Telemetry Queue- Queue by which Core1 returns axis telemetry data to Core0.

* Core1 Command Queue- Queue by which Core0 sends general instructions to Core1.

* Core1 Response Queue- Queue by which Core1 sends responses back to Core0.

## Transferring Desired States to Core1

Desired State Variables are transferred to Core1 via the Desired State Variable Queue. At an interval specified by the *servo_update_interval_us* and the *desired_state_update_interval_multiplier* RAM Variables, Core1 pops desired states off of the Desired State Variable Queue and places them into Core1's *desired_state_variable* RAM variable. If the Desired State Variable Queue is empty, Core1's *desired_state_variable* RAM variable is not modified.

## Reporting Telemetry from Core1

Servo state information, also called telemetry, is transferred from Core1 to Core0 via the Telemetry Queue. At an interval specified by the *servo_update_interval_us* and the *telemetry_reporting_interval_multiplier* RAM Variables, Core1 places a set of state variables corresponding to the current time into the Telemetry Queue. Core0 polls the telemetry queue and when it contains a set of data, transmits the telemetry via USB back to the host.

The following information is always placed into the Telemetry Queue:
* Time since servo was enabled (decimilliseconds)
* Desired state variable 
* Actual state variable
* Motor Supply Voltage
* Control Effort (millivolts) 

The telemetry information communicated by Core0 back to the host is set by the *telemetry_reporting_mode* RAM Variable.

## Core General Communication Transmission and Response Protocol

The general communication transmission and response protocol is used for the communication of general instructions from Core0 to Core1, primarily settings and configuration variables. 

* Commands are structured in two parts, an executive call followed by a single supporting input, which is always an integer.

* All executive calls are integers and interpreted in a switch/case jump table.

* Executive call numbers are intended to parallel executive calls made over USB, mainly for code readability.

* After carrying out each instruction sent by Core0, Core1 responds back via the Core1 Response Queue with the executive call followed by a $1$, verifying that the call was received and executed.

* All executive calls are processed and performed in the order they are received.

* Executive calls are low priority, not real time, and do not interrupt Core1's function loops. Instead, Core1 polls this communication exchange when it is free of its other tasks.

## Executive Call Table of Contents

[Executive Call 0-5 RESERVED](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol#executive-calls-0-5-reserved)

[Executive Call 6: Set Servo Enable](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol#executive-call-6-set-servo-enable)

[Executive Call 7: Set Servo Loop Interval](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol#executive-call-7-set-servo-loop-interval-decimilliseconds)

[Executive Call 8: Set Desired State Variable Update Interval Multiplier](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol#executive-call-8-set-desired-state-variable-update-interval-multiplier)

[Executive Call 9: Set Motion Control Mode](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol#executive-call-9-set-motion-control-mode)

[Executive Call 10: Set Proportional Gain](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol#executive-call-10-set-proportional-gain)

[Executive Call 11: Set Derivative Gain](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol#executive-call-11-set-derivative-gain)

[Executive Call 12: Set Integral Gain](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol#executive-call-12-set-integral-gain)

[Executive Call 13-15: RESERVED](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol#executive-calls-13-15-reserved)

[Executive Call 16-20: RESERVED]()

[Executive Call 21: Enable Simulated Servo]()

[Executive Call 22: Set Simulated Servo Update Interval]()

[Executive Call 23: Set Simulated Motor Voltage]()

[Executive Call 24: Set Simulated Servo Torque Constant]()

[Executive Call 25: Set Simulated Servo Winding Resistance]()

[Executive Call 26: Set Simulated Servo Counts Per Revolution]()

[Executive Call 27: Set Simulated Servo Inertia]()

[Executive Call 28-29: RESERVED]()

[Executive Call 30: Measure Motor Power Supply Voltage]()

[Executive Call 31: Set Static Motor Power Supply Voltage]()

[Executive Call 32: RESERVED]()

[Executive Call 33: Set/Get Position in Counts]()

[Executive Call 34-35: RESERVED]()

[Executive Call 36: Set Telemetry Reporting Mode]()

[Executive Call 37: Set Set/Get Telemetry Reporting Interval Multiplier]()

[Executive Call 38-39: RESERVED]()

[Executive Call 40: Set Error Voltage Limit]()

[Executive Call 41: Set Counts Error Limit]()

[Executive Call 41: Set Counts Velocity Error Limit]()

[Executive Call 43-44: RESERVED()

## Executive Call Detailed Descriptions

### **Executive Calls 0-5: RESERVED**

These executive calls currently do nothing. No supporting arguments are permitted. Sending any of these executive calls will cause core1 to return $X$ and $0$ via the Core1 Response Queue.

$0$ indicates the command was not accepted and $X$ identifies the invalid executive call that was sent.

### **Executive Call 6: Set Servo Enable**

This call will enable or disable the main servo loop. This executive call accepts a single supporting argument which determines whether the servo is enabled or not ( $0- disabled$ or $1- enabled$).

Sending any argument other than $1$ or $-1$ is equivalent to $0$.

After receiving this call, if the argument differs from the core1 copy of the *servo_enable* RAM Variable, the core1 RAM variable copy of *servo_enable* is modified to the input supporting argument and the servo loop is appropriately enabled or disabled utilizing the state variable designated by the core1 copy of the *control_mode* RAM Variable. 

### **Executive Call 7: Set Servo Loop Interval (decimilliseconds)**

This call modifies the core1 copy of the RAM variable value *servo_update_interval_us*, which sets the period of the main servo loop, $dt_c$, in microseconds.

This executive call accepts a single supporting argument which is an integer corresponding to the desired servo loop interval in decimilliseconds (tenths of a millisecond).

After receiving this call, if the argument differs from the core1 copy of the *servo_update_interval_us* RAM Variable, core1 updates its own copy of *servo_update_interval_us*  to the input supporting argument.

### **Executive Call 8: Set Desired State Variable Update Interval Multiplier**

This call modifies the core1 copy of the RAM variable value *desired_state_update_interval_multiplier*, which sets the number of main servo loops that are called before the next desired state is removed from the Desired State Variable Queue.

This executive call accepts a single supporting argument which is the desired number of main servo loops to be called before the next state variable is removed from the Desired State Variable Queue.

After receiving this call, if the argument differs from the core1 copy of the *desired_state_update_interval_multiplier* RAM Variable, the core1 RAM variable copy of *desired_state_update_interval_multiplier* is modified to the input supporting argument. 

### **Executive Call 9: Set Motion Control Mode**

This call modifies the core1 copy of the RAM variable value *control_mode*, which determines the state variable to be controlled.

This executive call accepts a single supporting argument which is the desired control mode.

After receiving this call, if the argument differs from the core1 copy of the *control_mode* RAM Variable, the core1 RAM variable copy of *control_mode* is modified to the input supporting argument.

The following control modes are available:

1. Absolute Position Mode, Counts
2. Absolute Velocity Mode, Counts

#### **Absolute Position Mode, Counts**

In the counts absolute position mode, the Desired State Variable Queue is assumed to be filled with axis positions in counts, corresponding to the counts of the quadrature encoder on the motor.
 
#### **Absolute Velocity Mode, Counts**

In the counts absolute velocity mode, the Desired State Variable Queue is assumed to be filled with axis velocities in counts/second, corresponding to the counts of the quadrature encoder on the motor.

In velocity control mode, the hardware quadrature counter is reset to $0$ every $60$ seconds.

### **Executive Call 10: Set Proportional Gain**

This call modifies the core1 copy of the RAM variable value *proportional_gain*, which corresponds to the proportional gain of the controller.

After receiving this call, if the argument differs from the core1 copy of the core1 copy of the  *proportional_gain* RAM Variable, the core1 RAM variable copy of *proportional_gain* is modified to the input supporting argument.

### **Executive Call 11: Set Derivative Gain**

This call modifies the core1 copy of the RAM variable value *derivative_gain*, which corresponds to the derivative gain of the controller.

After receiving this call, if the argument differs from the core1 copy of the core1 copy of the  * derivative_gain* RAM Variable, the core1 RAM variable copy of * derivative_gain* is modified to the input supporting argument.

### **Executive Call 12: Set Integral Gain**

This call modifies the core1 copy of the RAM variable value *integral_gain*, which corresponds to the integral gain of the controller.

After receiving this call, if the argument differs from the core1 copy of the core1 copy of the  * integral_gain* RAM Variable, the core1 RAM variable copy of * integral_gain* is modified to the input supporting argument.

### **Executive Calls 13-15: RESERVED**


These executive calls currently do nothing. No supporting arguments are permitted. Sending any of these executive calls will cause core1 to return $X$ and $0$ via the Core1 Response Queue.

$0$ indicates the command was not accepted and $X$ identifies the invalid executive call that was sent.

### **Executive Call 16: Deadhead Home Servo**

This executive call is used to calibrate the zero position of the quadrature encoder at the physical end of travel of the servo axis.

This executive call accepts a single supporting argument which assigns which direction the axis should dead head ( $1$ for Forward, $-1$ for Reverse). The below example deadheads the servo in the forward direction:

    16 1

Any positive number is equivalent to $1$ and any negative number is equivalent to $-1$. A supporting argument of $0$ is ignored.

After receiving this call, the following occur:
* The servo loop is disabled
* The Control Mode is modified to $2$ (Absolute Velocity Mode, Counts)
* The Desired State Variable Queue is purged and emptied.
* The servo loop is enabled
* The Deadhead Home Velocity RAM Variable is inserted into the Desired State Variable Queue
* Either of the two conditions listed below complete the homing process:
    - The axis hits a physical stop, stopping motion and causing the control voltage to increase until it meets the Deadhead Home Voltage Limit RAM Variable.
    - A duration equal to the Deadhead Home Timeout passes.
* The servo loop is disabled. A zero is inserted into the Desired State Variable Queue. The quadrature counter is reset. 
* The control_mode is reset to its value before deadhead homing.
* The servo_enable is reset to its value before deadhead homing.

If the debug flag for this executive call is set to 1

    DEADHEAD HOME ENDSTOP \n

will be returned if the home was completed due to the control motor voltage exceeding *deadhead_home_voltage_limit* or

    DEADHEAD HOME TIMEOUT \n

if the home was completed after a duration of *deadhead_home_timeout*.

### **Executive Calls 17: Set/Get Deadhead Home Voltage Limit**

This call modifies the RAM variable value *deadhead_home_voltage_limit*, which corresponds to the voltage threshold at which the homing sequence is complete.

After receiving this call, if the argument differs from the core0 copy of the *deadhead_home_voltage_limit* RAM Variable, the core0 RAM variable copy of *deadhead_home_voltage_limit* is modified to the input supporting argument.

This executive call accepts a single supporting argument which is the desired deadhead home voltage limit in millivolts. The below example sets the *deadhead_home_voltage_limit* to 10V:

    17 10000

If the supporting argument is $-1$, then the *deadhead_home_voltage_limit* is queried instead of being set and the following is returned:

    DEADHEAD_HOME_VOLTAGE_LIMIT X \n

where $X$ is the value of *deadhead_home_voltage_limit*.

If the debug flag for this executive call is set to 1

    DEADHEAD_HOME_VOLTAGE_LIMIT SET TO X \n

will be returned indicating that the deadhead home voltage limit has been set to $X$.

### **Executive Calls 18: Set/Get Deadhead Home Timeout**

This call modifies the RAM variable value *deadhead_home_timeout*, which corresponds to the duration after which the homing sequence is complete.

After receiving this call, if the argument differs from the core0 copy of the *deadhead_home_timeout* RAM Variable, the core0 RAM variable copy of *deadhead_home_timeout* is modified to the input supporting argument.

This executive call accepts a single supporting argument which is the desired deadhead home timeout period limit in seconds. The below example sets the *deadhead_home_timeout* to 10 seconds:

    18 10

If the supporting argument is $-1$, then the *deadhead_home_timeout* is queried instead of being set and the following is returned:

    DEADHEAD_HOME_TIMEOUT X \n

where $X$ is the value of *deadhead_home_timeout*.

If the debug flag for this executive call is set to 1

    DEADHEAD_HOME_TIMEOUT SET TO X \n

will be returned indicating that the deadhead home timeout period has been set to $X$.

### **Executive Calls 19: Set/Get Deadhead Home Velocity**

This call modifies the RAM variable value *deadhead_home_velocity*, which corresponds to the speed at which deadhead homing is performed.

After receiving this call, if the argument differs from the core0 copy of the *deadhead_home_velocity* RAM Variable, the core0 RAM variable copy of *deadhead_home_velocity* is modified to the input supporting argument.

This executive call accepts a single supporting argument which is the desired deadhead home velocity in counts/seconds. The below example sets the *deadhead_home_velocity* to 400 counts per second:

    19 400

If the supporting argument is $-1$, then the *deadhead_home_velocity* is queried instead of being set and the following is returned:

    DEADHEAD_HOME_VELOCITY X \n

where $X$ is the value of *deadhead_home_timeout*.

If the debug flag for this executive call is set to 1

    DEADHEAD_HOME_VELOCITY SET TO X \n

will be returned indicating that the deadhead home velocity has been set to $X$.

### **Executive Calls 20: Set/Get Deadhead Home Velocity in Axis Output Units**

This call modifies the RAM variable value *deadhead_home_velocity*, which corresponds to the speed at which deadhead homing is performed.

After receiving this call, the supporting argument is multiplied by the *gear_ratio* RAM Variable and if the argument differs from the core0 copy of the *deadhead_home_velocity* RAM Variable, the core0 RAM variable copy of *deadhead_home_velocity* is modified to the input supporting argument multiplied by the *gear_ratio* RAM Variable.

This executive call accepts a single supporting floating point argument which is the desired deadhead home velocity in axis_output_units per second. If the axis output units were inches, the below example sets the *deadhead_home_velocity* to 3.2 inches per second:

    20 3.2

If the supporting argument is $-1$, then the *deadhead_home_velocity* in axis output units is queried instead of being set and the following is returned:

    DEADHEAD_HOME_VELOCITY X \n

where $X$ is the value of *deadhead_home_timeout* in axis_output_units per second.

If the debug flag for this executive call is set to 1

    DEADHEAD_HOME_VELOCITY SET TO X \n

will be returned in axis_output_units per second indicating that the deadhead home velocity has been set to $X$.

If the debug flag for this executive call is set to 2

    DEADHEAD_HOME_VELOCITY SET TO X \n

will be returned in counts per second indicating that the deadhead home velocity has been set to $X$.

If the debug flag for this executive call is set to 3

    DEADHEAD_HOME_VELOCITY SET TO X Z \n

will be returned where X is deadhead home velocity in axis_output_units per second and Z is the deadhead home velocity in counts per second.

### **Executive Call 21: Enable Simulated Servo**

This call modifies the RAM variable value *simulated_servo_enable*, which corresponds to whether the simulated servo is enabled. ( $0- disabled, 1- enabled$). If the simulated servo is enabled, the physical motor hardware is ignored and not controlled.

After receiving this call, if the argument differs from the core0 copy of the *simulated_servo_enable* RAM Variable, the following occur:
* The core0 RAM variable copy of *simulated_servo_enable* is modified to the input supporting argument
* Core1 is instructed to end its servo loop
* Core1 is instructed to update its own internal copy of the *simulated_servo_enable* RAM Variable.
* If *simulated_servo_enable* is $1$, the simulated servo loop is started on Core1.
* If *servo_enable* and *simulated_servo_enable* is $1$, core1 is instructed to start its simulated servo control loop.
* If *servo_enable* is 1 and *simulated_servo_enable* is $0$, core 1 is instructed to start its standard servo loop (to control physical servo hardware)

This executive call accepts a single supporting argument which is whether the simulated servo is enabled. The below example enables the simulated servo by setting *simulated_servo_enable* to 1:

    21 1

If the supporting argument is any number other than $0$ or $-1$ the simulated servo is enabled.

If the supporting argument is $-1$, then the *simulated_servo_enable* is queried instead of being set and the following is returned:

    SIMULATED_SERVO_ENABLE X \n

where $X$ is the value of *simulated_servo_enable*.

If the debug flag for this executive call is set to 1

    SIMULATED_SERVO_ENABLE SET TO X \n

will be returned indicating in $X$ with a $0$ or $1$ whether the simulated servo has been enabled.

### **Executive Call 22: Set/Get Simulated Servo Update Interval**

This call modifies the RAM variable value *simulated_servo_update_interval_us*, which corresponds to the period of the simulated servo solver update rate in microseconds.

This executive call accepts a single supporting argument which is an integer corresponding to the desired simulated servo solver update time step in decimilliseconds (tenths of a millisecond). Pay close attention to the units of the supporting argument, decimilliseconds, which was chosen to help prevent unrealistic choices of simulated servo motor solver time step. The below example sets the *simulated_servo_update_interval_us* $dt_s$ to 1 decimillisecond:

    22 1

After receiving this call, if the argument differs from the core0 copy of the *simulated_servo_update_interval_us* RAM Variable, the following occur:
* The core0 RAM variable copy of *simulated_servo_update_interval_us* is modified to the input supporting argument
* If *simulated_servo_enable* is 1, Core1 is instructed to end its servo loop and simulated servo loop
* Core1 updates its own internal copy of the *simulated_servo_update_interval_us* RAM Variable.
* If *servo_enable* and *simulated_servo_enable* is $1$, core1 is instructed to start its simulated servo control loop.

If the supporting argument is $-1$, then the *simulated_servo_update_interval_us* is queried instead of being set and the following is returned:

    SIMULATED_SERVO_UPDATE_INTERVAL_US X \n

where $X$ is the value of *simulated_servo_update_interval_us*.

If the debug flag for this executive call is set to 1

    SIMULATED SERVO UPDATE INTERVAL US SET TO X \n

will be returned indicating that the simulated servo update interval has been modified to $X$.

### **Executive Call 23: Set/Get Simulated Motor Voltage**

This call modifies the RAM variable value *simulated_servo_voltage_mv*, which corresponds to the simulated motor's power source voltage.

This executive call accepts a single supporting argument which is an integer corresponding to the simulated motor voltage in millivolts. The below example sets the *simulated_servo_voltage_mv* to 24V:

    23 24000

After receiving this call, if the argument differs from the core0 copy of the *simulated_servo_voltage_mv* RAM Variable, the following occur:
* The core0 RAM variable copy of *simulated_servo_voltage_mv* is modified to the input supporting argument
* If *simulated_servo_enable* is 1, Core1 is instructed to end its servo loop and simulated servo loop
* Core1 updates its own internal copy of the *simulated_servo_voltage_mv* RAM Variable.
* If *servo_enable* and *simulated_servo_enable* is $1$, core1 is instructed to start its simulated servo control loop.

If the supporting argument is $-1$, then the *simulated_servo_voltage_mv* is queried instead of being set and the following is returned:

    SIMULATED_SERVO_VOLTAGE_mV X \n

where $X$ is the value of *simulated_servo_voltage_mv*.

If the debug flag for this executive call is set to 1

    SIMULATED SERVO VOLTAGE mV SET TO X \n

will be returned indicating that the simulated motor voltage has been modified to $X$ mV.

### **Executive Call 24: Change Simulated Servo Torque Constant**

This call modifies the RAM variable value *simulated_servo_torque_constant_mNm_per_amp*, which corresponds to the simulated motor's torque constant.

This executive call accepts a single supporting argument which is a float corresponding to the simulated motor torque constant in millinewton meters per ampere. The below example sets the *simulated_servo_torque_constant_mNm_per_amp* to 0.040:

    24 0.040

After receiving this call, if the argument differs from the core0 copy of the *simulated_servo_torque_constant_mNm_per_amp* RAM Variable, the following occur:
* The core0 RAM variable copy of *simulated_servo_torque_constant_mNm_per_amp* is modified to the input supporting argument
* If *simulated_servo_enable* is 1, Core1 is instructed to end its servo loop and simulated servo loop
* Core1 updates its own internal copy of the *simulated_servo_torque_constant_mNm_per_amp* RAM Variable.
* Core1 computes and updates the simulated forward constant and simulated damping constant.
* If *servo_enable* and *simulated_servo_enable* is $1$, core1 is instructed to start its simulated servo control loop.

If the supporting argument is $-1$, then the *simulated_servo_voltage_mv* is queried instead of being set and the following is returned:

    SIMULATED_SERVO_TORQUE_CONSTANT_mNm_per_amp X \n

where $X$ is the value of *simulated_servo_voltage_mv*.

If the debug flag for this executive call is set to 1

    SIMULATED SERVO TORQUE CONSTANT (mNm per amp) SET TO X \n

will be returned indicating that the simulated motor voltage has been modified to $X$ mNm per amp.

### **Executive Call 25: Change Simulated Servo Winding Resistance**

This call modifies the RAM variable value *simulated_servo_winding_resistance_ohms*, which corresponds to the simulated motor's winding resistance.

This executive call accepts a single supporting argument which is a float corresponding to the simulated motor's winding resistance in ohms. The below example sets the *simulated_servo_winding_resistance_ohms* to 4.2 ohms:

    25 4.2

After receiving this call, if the argument differs from the core0 copy of the *simulated_servo_winding_resistance_ohms* RAM Variable, the following occur:
* The core0 RAM variable copy of *simulated_servo_winding_resistance_ohms* is modified to the input supporting argument
* If *simulated_servo_enable* is 1, Core1 is instructed to end its servo loop and simulated servo loop
* Core1 updates its own internal copy of the *simulated_servo_winding_resistance_ohms* RAM Variable.
* Core1 computes and updates the simulated forward constant and simulated damping constant.
* If *servo_enable* and *simulated_servo_enable* is $1$, core1 is instructed to start its simulated servo control loop.

If the supporting argument is $-1$, then the *simulated_servo_winding_resistance_ohms* is queried instead of being set and the following is returned:

    SIMULATED_SERVO_RESISTANCE_OHMS X \n

where $X$ is the value of *simulated_servo_winding_resistance_ohms*.

If the debug flag for this executive call is set to 1

    SIMULATED_SERVO_RESISTANCE_OHMS SET TO X \n

will be returned indicating that the simulated motor winding resistance has been set to $X$ ohms.

### **Executive Call 26: Change Simulated Servo Counts Per Revolution**

This call modifies the RAM variable value *simulated_servo_counts_per_revolution*, which corresponds to the simulated servo motor's encoder count density.

This executive call accepts a single supporting argument which is an integer corresponding to the simulated motor encoder's counts per revolution. The below example sets the *simulated_servo_counts_per_revolution* to 500 counts per revolution:

    26 500

After receiving this call, if the argument differs from the core0 copy of the *simulated_servo_counts_per_revolution* RAM Variable, the following occur:
* The core0 RAM variable copy of *simulated_servo_counts_per_revolution* is modified to the input supporting argument
* If *simulated_servo_enable* is 1, Core1 is instructed to end its servo loop and simulated servo loop
* Core1 updates its own internal copy of the *simulated_servo_counts_per_revolution* RAM Variable.
* Core1 computes and updates the simulated forward constant and simulated damping constant.
* If *servo_enable* and *simulated_servo_enable* is $1$, core1 is instructed to start its simulated servo control loop.

If the supporting argument is $-1$, then the *simulated_servo_counts_per_revolution* is queried instead of being set and the following is returned:

    SIMULATED_SERVO_COUNTS_PER_REVOLUTION X \n

where $X$ is the value of *simulated_servo_counts_per_revolution*.

If the debug flag for this executive call is set to 1

    SIMULATED_SERVO_COUNTS_PER_REVOLUTION SET TO X \n

will be returned indicating that the simulated motor winding resistance has been set to $X$ counts per revolution.


### **Executive Call 27: Change Simulated Servo Inertia**

This call modifies the RAM variable value *simulated_servo_inertia_kg_m2*, which corresponds to the simulated servo motor's encoder count density.

This executive call accepts a single supporting argument which is a float corresponding to the simulated motor's inertia in kilograms*meters^2. The below example sets the *simulated_servo_inertia_kg_m2* to 0.032 kg*m^2:

    27 0.032

After receiving this call, if the argument differs from the core0 copy of the *simulated_servo_inertia_kg_m2* RAM Variable, the following occur:
* The core0 RAM variable copy of *simulated_servo_inertia_kg_m2* is modified to the input supporting argument
* If *simulated_servo_enable* is 1, Core1 is instructed to end its servo loop and simulated servo loop
* Core1 updates its own internal copy of the *simulated_servo_inertia_kg_m2* RAM Variable.
* Core1 computes and updates the simulated forward constant and simulated damping constant.
* If *servo_enable* and *simulated_servo_enable* is $1$, core1 is instructed to start its simulated servo control loop.

If the supporting argument is $-1$, then the *simulated_servo_inertia_kg_m2* is queried instead of being set and the following is returned:

    SIMULATED_SERVO_INERTIA_KG_M2 X \n

where $X$ is the value of *simulated_servo_inertia_kg_m2*.

If the debug flag for this executive call is set to 1

    SIMULATED_SERVO_INERTIA_KG_M2 SET TO X \n

will be returned indicating that the simulated motor winding resistance has been set to $X$ kg*m^2.

### **Executive Call 28: Set/Get Simulated Servo Gear Ratio**

This call modifies the RAM variable value *simulated_servo_gear_ratio*, which corresponds to the simulated servo's ratio of counts per axis output units (inches, millimeters, etc.).

This executive call accepts a single supporting argument which is a float corresponding to the simulated servo's ratio of counts per axis output units (inches, millimeters, etc.). The below example sets the *simulated_servo_gear_ratio* to 5294.4:

    28 5294.4

After receiving this call, if the argument differs from the core0 copy of the *simulated_servo_gear_ratio* RAM Variable, the core0 RAM variable *simulated_servo_gear_ratio* is modified to the input supporting argument.

If the supporting argument is $-1$, then the *simulated_servo_gear_ratio* is queried instead of being set and the following is returned:

    SIMULATED_SERVO_GEAR_RATIO X \n

where $X$ is the value of *simulated_servo_gear_ratio*.

If the debug flag for this executive call is set to 1

    SIMULATED_SERVO_GEAR_RATIO SET TO X \n

will be returned indicating that the simulated servo gear ratio has been set to $X$.

### **Executive Call 29: Set/Get Gear Ratio**

This call modifies the RAM variable value *gear_ratio*, which corresponds to the servo's ratio of counts per axis output units (inches, millimeters, etc.).

This executive call accepts a single supporting argument which is a float corresponding to the servo's ratio of counts per axis output units (inches, millimeters, etc.). The below example sets the *gear_ratio* to 5294.4:

    29 5294.4

After receiving this call, if the argument differs from the core0 copy of the *gear_ratio* RAM Variable, the core0 RAM variable *gear_ratio* is modified to the input supporting argument.

If the supporting argument is $-1$, then the *gear_ratio* is queried instead of being set and the following is returned:

    GEAR_RATIO X \n

where $X$ is the value of *gear_ratio*.

If the debug flag for this executive call is set to 1

    GEAR_RATIO SET TO X \n

will be returned indicating that the gear ratio has been set to $X$.

### **Executive Call 30: Measure Motor Power Supply Voltage**

This call causes the motor power supply voltage to be measured and returned in millivolts. The executive call does not accept any supporting arguments. 

    30

For example, if the motor power supply were currently 1300 millivolts

    MOTOR_POWER_SUPPLY_VOLTAGE 1300

would be returned.

### **Executive Call 31: Set/Get Static motor Power Supply Voltage**

This call modifies the RAM variable value *static_motor_power_supply_voltage*, which corresponds to fixing the motor power supply voltage to a pre-defined value rather than using the on-board voltage measurement circuit.

This executive call accepts a single supporting argument which is an integer corresponding to the motor power supply voltage in millivolts. The below example sets the *static_motor_power_supply_voltage* to 24V:

    31 24000

If this variable is set to a positive number, it is used in place of the on-board voltage measurement circuit. If this variable is set to a negative number it is ignored.

After receiving this call, if the argument differs from the core0 copy of the *static_motor_power_supply_voltage* RAM Variable, the following occur:
* The core0 RAM variable copy of *static_motor_power_supply_voltage* is modified to the input supporting argument
* Core1 is instructed to end its servo loop
* Core1 updates its own internal copy of the *static_motor_power_supply_voltage* RAM Variable.
* If *servo_enable* is $1$, core1 starts its servo loop. 

If the supporting argument is $-1$, then the *static_motor_power_supply_voltage* is queried instead of being set and the following is returned:

    STATIC_MOTOR_POWER_SUPPLY_VOLTAGE X \n

where $X$ is the value of *static_motor_power_supply_voltage*.

If the debug flag for this executive call is set to 1

    STATIC_MOTOR_POWER_SUPPLY_VOLTAGE SET TO X \n

will be returned indicating that the gear ratio has been set to $X$.

### **Executive Call 32: Set/Get Device Name**

This call modifies the RAM variable value *device_name*, which corresponds to the permanent identifier for the device.

This executive call accepts a single supporting argument which is a string corresponding to the desired device name. The below example sets the *device_name* to "ROBOT_ARM_LEFT":

    32 ROBOT_ARM_LEFT

After receiving this call, if the argument differs from the core0 copy of the *device_name* RAM Variable, the core0 RAM variable *device_name* and the flash variable *device_name* are modified to the input supporting argument.

Spaces are not permitted in the device name. The device name is limited to 25 characters. If supporting argument is greater than 25 characters 

    E32 DEVICE_NAME_EXCEEDS_25_CHARACTER_LIMIT

will be returned indicating that the device name was too long and the device name will not be changed.

If the supporting argument is $-1$, then the *device_name* is queried instead of being set and the following is returned:

    DEVICE_NAME X \n

where $X$ is the string *device_name*.

If the debug flag for this executive call is set to 1

    DEVICE_NAME SET TO X \n

will be returned indicating that the device name has been set to $X$.

### **Executive Call 33: Set/Get Position in Counts**

This call manually adjusts the encoder quadrature counter.

This executive call accepts a single supporting argument which is an integer corresponding to the number of counts to adjust the quadrature counter to. The below example sets the quadrature counter to 300000 counts:

    33 300000

The maximum counts on the quadrature counter are dictated by the limits of a signed 32-bit integer, $\pm 2,147,483,647$.

If *simulated_servo_enable* is 1, then the simulated quadrature counter is modified, otherwise, the quadrature counter in the programmable io block that decodes the encoder signal is modified. Note that changing the quadrature counter does not change the desired state variable. Motion will occur if the servo is enabled and the desired state variable differs from the new quadrature position. 

After receiving this call, Core1 is instructed to update its quadrature encoder to the number given in the supporting argument. 

If the supporting argument is $-1$, then the quadrature counter is queried instead of being set and the following is returned:

    QUADRATURE_POSITION_COUNTS X \n

where $X$ is the value of the quadrature counter in counts.

If the debug flag for this executive call is set to 1

    QUADRATURE_POSITION_COUNTS SET TO X \n

will be returned indicating that the quadrature counter has been set to $X$.

### **Executive Call 34: Set/Get Position in Axis Output Units**

This call manually adjusts the encoder quadrature counter.

This executive call accepts a single supporting argument which is a float corresponding to the position to adjust the quadrature counter to in axis output units (inches, millimeters, etc). The below example sets the quadrature counter to 2.4 axis output units:

    34 2.4

If *simulated_servo_enable* is 1, then the simulated quadrature counter is modified, otherwise, the quadrature counter in the programmable io block that decodes the encoder signal is modified. Note that changing the quadrature counter does not change the desired state variable. Motion will occur if the servo is enabled and the desired state variable differs from the new quadrature position. 

After receiving this call, the supporting argument received is multiplied by the *simulated_gear_ratio* if *simulated_servo_enable* is 1 or the *gear_ratio* otherwise. Core1 is instructed to update its quadrature encoder to the supporting argument multiplied by the appropriate gear ratio.

If the supporting argument is $-1$, then the quadrature counter is queried in axis output units instead of being set and the following is returned:

    QUADRATURE_POSITION_AXIS_OUTPUT_UNITS X \n

where $X$ is the value of the quadrature counter in axis output units.

If the debug flag for this executive call is set to 1

    QUADRATURE_POSITION_AXIS_OUTPUT_UNITS SET TO X \n

will be returned indicating that the quadrature counter has been set to $X$ in axis output units.

If the debug flag for this executive call is set to 2

    QUADRATURE_POSITION SET TO X AOU Y COUNTS \n

will be returned indicating that the quadrature position has been set to $X$ axis output units and $Y$ counts.

### **Executive Call 35: Clear Desired State Variable Queue**

This call clears the Desired State Variable Queue.

This executive call does not accept any single supporting arguments. The below example clears the Desired State Variable Queue:

    35

After receiving this call, core0 removes all desired state variables from the desired state variable queue.

If the debug flag for this executive call is set to 1

    DESIRED_STATE_VARIABLE_QUEUE CLEARED \n

will be returned indicating that the desired state variable queue has been cleared.

### **Executive Call 36: Set/Get Telemetry Reporting Mode**

This call modifies the telemetry reporting mode which determines the structured output returned for the purposes of tuning the controller and verifying axis output.

This executive call accepts a single supporting argument which is an integer that defines the desired telemetry reporting mode. Telemetry reporting is formatted as a comma separated list of outputs bookended on either side by a slash and asterisk. 

This executive call accepts a single supporting argument which specifies the telemetry reporting mode. The below example sets the *telemetry_reporting_mode* RAM variable to 1:

    36 1

Sending any argument other than a valid mode number or $-1$ is equivalent to $0$.

An example report conforming to mode 1 (Time and Voltage Measurement) is provided below:

    /*100,12450*/

After receiving this call, if the argument differs from the core0 copy of the *telemetry_reporting_mode* RAM Variable, the following occur:
* The core0 RAM variable copy of *telemetry_reporting_mode* is modified to the input supporting argument
* Core1 is instructed to update its internal copy of *telemetry_reporting_mode* and begin communicating the appropriate information back to core0 during the servo loop.

#### Mode 0, Telemetry Reporting Off

#### Mode 1, Time and Voltage Measurement

#### Mode 2, Time, Actual Position

#### Mode 3, Time, Desired Position, Actual Position, Control Voltage

If the supporting argument is $-1$, then the *telemetry_reporting_mode* is queried instead of being set and the following is returned:

    TELEMETRY_REPORTING_MODE X \n

where $X$ is the value of *telemetry_reporting_mode*.

If the debug flag for this executive call is set to 1

    TELEMETRY_REPORTING_MODE SET TO X \n

will be returned indicating that the telemetry reporting mode has been set to $X$.

### **Executive Call 37: Set/Get Telemetry Reporting Interval Multiplier**

This call will modify the Telemetry Reporting Interval Multiplier. This executive call accepts a single supporting argument which specifies the number of servo loops between each telemetry report. The below example sets the *telemetry_reporting_interval_multiplier* RAM variable to 10:

    37 10

Sending any argument other than a positive number or $-1$ is equivalent to $1$.

After receiving this call, if the argument differs from the core0 copy of the *telemetry_reporting_interval_multiplier* RAM Variable, the following occur:
* The core0 RAM variable copy of *telemetry_reporting_interval_multiplier* is modified to the input supporting argument
* Core1 is instructed to update its internal copy of *telemetry_reporting_interval_multiplier*

If the supporting argument is $-1$, then the *servo_enable* is queried instead of being set and the following is returned:

    TELEMETRY_REPORTING_INTERVAL_MULTIPLIER X \n

where $X$ is the value of *telemetry_reporting_interval_multiplier*.

If the debug flag for this executive call is set to 1

    TELEMETRY_REPORTING_INTERVAL_MULTIPLIER SET TO X \n

will be returned indicating that the telemetry reporting interval multiplier has been set to $X$.

### **Executive Call 38: Set/Get Debug Flag**

This call sets the state for a single debug flag. 

This executive call accepts two supporting arguments. The first supporting argument is an integer which references the executive call who's debug flag will be set/get. The second supporting argument is the value to change the debug flag to. The below example sets the debug flag for executive call 35 to 1:

    37 35 1

After receiving this call, core0 modifies the appropriate entry in the debug flag array to the supporting argument.

If the second supporting argument is $-1$, then the executive call's debug flag is queried instead of being set and the following is returned:

    EXEC_CALL X DEBUG_FLAG Y \n

where $X$ is the executive call and $Y$ is the value of the debug flag.

If the debug flag for this executive call is set to 1

    EXEC_CALL X DEBUG_FLAG SET TO Y \n

where $X$ is the executive call and $Y$ is the value the debug flag was set to.

### **Executive Call 39: Set Multiple Debug Flags**

This call sets the values for multiple debug flags.

This executive call accepts multiple supporting arguments. The first supporting argument is the number of debug flags to set. The remaining arguments are call/flag value pairs that fulfill the same function described in executive call 37. The below example sets the debug flag for executive calls 1, 2, and 35 to 1:

    38 3 1 1 2 1 35 1

After receiving this call, core0 modifies the appropriate entries in the debug flag array to the supporting arguments

If any flag supporting arguments are $-1$, then the corresponding executive call's debug flag is queried instead of being set and the following is returned:

    EXEC_CALL X DEBUG_FLAG Y \n

where $X$ is the executive call and $Y$ is the value of the debug flag.

If the debug flag for this executive call is set to 1, a set of debug statements are returned, each following the form

    EXEC_CALL X DEBUG_FLAG SET TO Y \n

where $X$ is the executive call and $Y$ is the value the debug flag was set to.

### **Executive Call 40: Set Error Voltage Limit**

This call modifies the core1 copy of the RAM variable *error_voltage_limit*, which sets the control voltage at which to halt the servo loop and respond with an error back to Core0.

This executive call accepts a single supporting argument which is an integer corresponding to the halting control voltage.

After receiving this call, if the argument differs from the core1 copy of the *error_voltage_limit* RAM Variable, core1 updates its own copy of *error_voltage_limit*  to the input supporting argument.

### **Executive Call 41: Set Counts Error Limit**

This call modifies the core1 copy of the RAM variable *error_counts_limit*, which sets the counts error at which to halt the servo loop and respond with an error back to Core0. This error limit is only applicable when the desired state variable is counts.

This executive call accepts a single supporting argument which is an integer corresponding to the halting counts error.

After receiving this call, if the argument differs from the core1 copy of the *error_counts_limit* RAM Variable, core1 updates its own copy of *error_counts_limit* to the input supporting argument.

### **Executive Call 42: Set Counts Velocity Error Limit**

This call modifies the core1 copy of the RAM variable *error_counts_velocity_limit*, which sets the counts velocity error at which to halt the servo loop and respond with an error back to Core0.

This executive call accepts a single supporting argument which is an integer corresponding to the halting counts velocity error.

After receiving this call, if the argument differs from the core1 copy of the *error_counts_velocity_limit* RAM Variable, core1 updates its own copy of *error_counts_velocity_limit*  to the input supporting argument.
