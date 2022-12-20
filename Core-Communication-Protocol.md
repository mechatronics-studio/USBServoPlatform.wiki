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
* Error Status (0 if no error, otherwise contains a number corresponding to the executive call that sets the limits of the servo error that occurred).

The telemetry information communicated by Core0 back to the host is set by the *telemetry_reporting_mode* RAM Variable.

## Core General Communication Transmission and Response Protocol

The general communication transmission and response protocol is used for the communication of general instructions from Core0 to Core1, primarily settings and configuration variables. 

* Commands are structured in two parts, an executive call followed by two supporting inputs, an integer followed by a float. Core1 interprets the supporting inputs based on context.

* All executive calls are integers and interpreted in a switch/case jump table.

* Executive call numbers are intended to parallel executive calls made over USB, mainly for code readability.

* After carrying out each instruction sent by Core0, Core1 responds back via the Core1 Response Queue with the executive call followed by a $1$, verifying that the call was received and executed (the float supporting argument is set to -1, always)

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

[Executive Call 13-20: RESERVED](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol#executive-calls-13-20-reserved)

[Executive Call 21: Enable Simulated Servo](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol#executive-call-21-enable-simulated-servo)

[Executive Call 22: Set Simulated Servo Update Interval](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol#executive-call-22-set-simulated-servo-update-interval)

[Executive Call 23: Set Simulated Motor Voltage](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol#executive-call-23-set-simulated-motor-voltage)

[Executive Call 24: Set Simulated Servo Torque Constant](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol#executive-call-24-set-simulated-servo-torque-constant)

[Executive Call 25: Set Simulated Servo Winding Resistance](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol#executive-call-25-set-simulated-servo-winding-resistance)

[Executive Call 26: Set Simulated Servo Counts Per Revolution](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol#executive-call-26-set-simulated-servo-counts-per-revolution)

[Executive Call 27: Set Simulated Servo Inertia](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol#executive-call-27-set-simulated-servo-inertia)

[Executive Call 28: Set Simulated Servo Damping Coefficient](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol/#executive-call-28-set-simulated-servo-damping-coefficient)

[Executive Call 29: Set Simulated Servo Friction Torque](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol/#executive-call-29-set-simulated-servo-kinetic-friction-torque)

[Executive Call 30-31: RESERVED](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol#executive-calls-30-31-reserved)

[Executive Call 32: Measure Motor Power Supply Voltage](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol#executive-call-32-measure-motor-power-supply-voltage)

[Executive Call 33: Set Static Motor Power Supply Voltage](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol#executive-call-33-set-static-motor-power-supply-voltage)

[Executive Call 34: RESERVED](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol#executive-call-34-reserved)

[Executive Call 35: Set/Get Position in Counts](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol#executive-call-35-set-position-in-counts)

[Executive Call 36-37: RESERVED](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol#executive-call-36-37-reserved)

[Executive Call 38: Set Telemetry Reporting Mode](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol#executive-call-38-set-telemetry-reporting-mode)

[Executive Call 39: Set Set Telemetry Reporting Interval Multiplier](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol#executive-call-39-set-telemetry-reporting-interval-multiplier)

[Executive Call 40-41: RESERVED](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol#executive-call-40-41-reserved)

[Executive Call 42: Set Error Voltage Limit](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol#executive-call-42-set-error-voltage-limit)

[Executive Call 43: Set Counts Error Limit](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol#executive-call-43-set-counts-error-limit)

[Executive Call 44: RESERVED](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol#executive-calls-44-reserved)

[Executive Call 45: Set Counts Velocity Error Limit](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol#executive-call-45-set-counts-velocity-error-limit)

[Executive Call 46: RESERVED](https://github.com/mechatronics-studio/USBServoPlatform/wiki/Core-Communication-Protocol#executive-calls-46-reserved)

## Executive Call Detailed Descriptions

### **Executive Calls 0-5: RESERVED**

These executive calls currently do nothing. No supporting arguments are permitted. Sending any of these executive calls will cause core1 to return $X$ and $0$ via the Core1 Response Queue.

$0$ indicates the command was not accepted and $X$ identifies the invalid executive call that was sent.

### **Executive Call 6: Set Servo Enable**

This call will enable or disable the main servo loop ( $0- disabled$ or $1- enabled$).

Sending any argument other than $1$ is equivalent to $0$.

After receiving this call, if the argument differs from the core1 copy of the *servo_enable* RAM Variable, the core1 RAM variable copy of *servo_enable* is modified to the input supporting argument and the servo loop is appropriately enabled or disabled utilizing the state variable designated by the core1 copy of the *control_mode* RAM Variable. 

### **Executive Call 7: Set Servo Loop Interval (decimilliseconds)**

This call modifies the core1 copy of the RAM variable value *servo_update_interval_us*, which sets the period of the main servo loop, $dt_c$, in microseconds. This value cannot be negative and will be negated if a negative value is provided. This value cannot be zero and will be set to 1 if a zero value is provided.

After receiving this call, if the argument differs from the core1 copy of the *servo_update_interval_us* RAM Variable, core1 updates its own copy of *servo_update_interval_us* to the input supporting argument.

### **Executive Call 8: Set Desired State Variable Update Interval Multiplier**

This call modifies the core1 copy of the RAM variable value *desired_state_update_interval_multiplier*, which sets the number of main servo loops that are called before the next desired state is removed from the Desired State Variable Queue. This value cannot be negative and will be negated if a negative value is provided. This value cannot be zero and will be set to 1 if a zero value is provided.

After receiving this call, if the argument differs from the core1 copy of the *desired_state_update_interval_multiplier* RAM Variable, the core1 RAM variable copy of *desired_state_update_interval_multiplier* is modified to the input supporting argument. 

### **Executive Call 9: Set Motion Control Mode**

This call modifies the core1 copy of the RAM variable value *control_mode*, which determines the state variable to be controlled.

After receiving this call, if the argument differs from the core1 copy of the *control_mode* RAM Variable, the core1 RAM variable copy of *control_mode* is modified to the input supporting argument and the servo loop is modified to the appropriate servo loop for the specified control mode. If any invalid control mode is received, the default control mode is assumed.

The following control modes are available:

1. Absolute Position Mode, Counts (default)
2. Absolute Velocity Mode, Counts

#### **Absolute Position Mode, Counts**

In the counts absolute position mode, the Desired State Variable Queue is assumed to be filled with axis positions in counts, corresponding to the counts of the quadrature encoder on the motor.
 
#### **Absolute Velocity Mode, Counts**

In the counts absolute velocity mode, the Desired State Variable Queue is assumed to be filled with axis velocities in counts/second, corresponding to the counts of the quadrature encoder on the motor.

In velocity control mode, the hardware quadrature counter is reset to $0$ every $60$ seconds.

### **Executive Call 10: Set Proportional Gain**

This call modifies the core1 copy of the RAM variable value *proportional_gain*, which corresponds to the proportional gain of the controller. This value cannot be negative and will be negated if a negative value is provided. This value cannot be zero and will be set to 1 if a zero value is provided.

After receiving this call, if the argument differs from the core1 copy of the  *proportional_gain* RAM Variable, the core1 RAM variable copy of *proportional_gain* is modified to the input supporting argument.

### **Executive Call 11: Set Derivative Gain**

This call modifies the core1 copy of the RAM variable value *derivative_gain*, which corresponds to the derivative gain of the controller.

After receiving this call, if the argument differs from the core1 copy of the  * derivative_gain* RAM Variable, the core1 RAM variable copy of * derivative_gain* is modified to the input supporting argument. This value cannot be negative and will be negated if a negative value is provided. This value cannot be zero and will be set to 1 if a zero value is provided.

### **Executive Call 12: Set Integral Gain**

This call modifies the core1 copy of the RAM variable value *integral_gain*, which corresponds to the integral gain of the controller.

After receiving this call, if the argument differs from the core1 copy of the *integral_gain* RAM Variable, the core1 RAM variable copy of *integral_gain* is modified to the input supporting argument. This value cannot be negative and will be negated if a negative value is provided. This value cannot be zero and will be set to 1 if a zero value is provided.

### **Executive Calls 13-20: RESERVED**

These executive calls currently do nothing. No supporting arguments are permitted. Sending any of these executive calls will cause core1 to return $X$ and $0$ via the Core1 Response Queue.

$0$ indicates the command was not accepted and $X$ identifies the invalid executive call that was sent.

### **Executive Call 21: Enable Simulated Servo**

This call modifies the core1 copy of the RAM variable value *simulated_servo_enable*, which corresponds to whether the simulated servo is enabled. ( $0- disabled, 1- enabled$). If the simulated servo was previously disabled and now enabled, the simulated servo state variables are reset to zero. If the simulated servo is enabled, the physical motor hardware is ignored and not controlled.

If the supporting argument is any number other than $0$ the simulated servo is enabled.

### **Executive Call 22: Set Simulated Servo Update Interval**

This call modifies the core1 copy of the RAM variable value *simulated_servo_update_interval_us*, which corresponds to the period of the simulated servo solver update rate in microseconds.

This executive call's supporting argument is an integer corresponding to the desired simulated servo solver update time step in decimilliseconds (tenths of a millisecond).

After receiving this call, if the argument differs from the core1 copy of the *simulated_servo_update_interval_us* RAM Variable, the core1 RAM variable copy of *simulated_servo_update_interval_us* is modified to the input supporting argument.

### **Executive Call 23: Set Simulated Motor Voltage**

This call modifies the core1 copy of the RAM variable value *simulated_servo_voltage_mv*, which corresponds to the simulated motor's power source voltage.

After receiving this call, if the argument differs from the core1 copy of the *simulated_servo_voltage_mv* RAM Variable, the core1 RAM variable copy of *simulated_servo_voltage_mv* is modified to the input supporting argument.

### **Executive Call 24: Set Simulated Servo Torque Constant**

This call modifies the core1 copy of the RAM variable value *simulated_servo_torque_constant_Nm_per_amp*, which corresponds to the simulated motor's torque constant.

This executive call's supporting argument is an integer corresponding to the simulated motor's torque constant in nano-newton meters per amp.

After receiving this call, if the argument differs from the core1 copy of the core1 copy of the *simulated_servo_torque_constant_Nm_per_amp* RAM Variable, the core1 RAM variable copy of *simulated_servo_torque_constant_Nm_per_amp* is modified to the input supporting argument.

### **Executive Call 25: Set Simulated Servo Winding Resistance**

This call modifies the core1 copy of the RAM variable value *simulated_servo_winding_resistance_ohms*, which corresponds to the simulated motor's winding resistance.

This executive call's supporting argument is an integer corresponding to the simulated motor's winding resistance in milliohms.

After receiving this call, if the argument differs from the core1 copy of the *simulated_servo_winding_resistance_ohms* RAM Variable, the core1 RAM variable copy of *simulated_servo_winding_resistance_ohms* is modified to the input supporting argument.

### **Executive Call 26: Set Simulated Servo Counts Per Revolution**

This call modifies the core1 copy of the RAM variable value *simulated_servo_counts_per_revolution*, which corresponds to the simulated servo motor's encoder count density.

After receiving this call, if the argument differs from the core1 copy of the *simulated_servo_counts_per_revolution* RAM Variable, the core1 RAM variable copy of *simulated_servo_counts_per_revolution* is modified to the input supporting argument.

### **Executive Call 27: Set Simulated Servo Inertia**

This call modifies the core1 copy of the RAM variable value *simulated_servo_inertia_kg_m2*, which corresponds to the simulated servo motor's encoder count density.

This executive call's supporting argument is an integer corresponding to the simulated motor's inertia in milligrams*cm^2.

After receiving this call, if the argument differs from the core1 copy of the *simulated_servo_inertia_kg_m2* RAM Variable, the core1 RAM variable copy of *simulated_servo_inertia_kg_m2* is modified to the input supporting argument.

### **Executive Call 28: Set Simulated Servo Damping Coefficient**

This call modifies the core1 copy of the RAM variable value *simulated_servo_damping_drag_coefficient_Nm_sec_per_rad*, which corresponds to the simulated servo motor's damping coefficient.

This executive call's supporting argument is an integer corresponding to the simulated motor's damping coefficient in nanonewton*meters/(rad/s).

After receiving this call, if the argument differs from the core1 copy of the *simulated_servo_damping_drag_coefficient_Nm_sec_per_rad* RAM Variable, the core1 RAM variable copy of *simulated_servo_damping_drag_coefficient_Nm_sec_per_rad* is modified to the input supporting argument.

### **Executive Call 29: Set Simulated Servo Kinetic Friction Torque**

This call modifies the core1 copy of the RAM variable value *simulated_servo_kinetic_friction_torque_Nm*, which corresponds to the simulated servo motor's kinetic friction torque.

This executive call's supporting argument is an integer corresponding to the simulated motor's kinetic friction torque in nanonewton*meters.

After receiving this call, if the argument differs from the core1 copy of the *simulated_servo_kinetic_friction_torque_Nm* RAM Variable, the core1 RAM variable copy of *simulated_servo_kinetic_friction_torque_Nm* is modified to the input supporting argument.

### **Executive Calls 30-31: RESERVED**

These executive calls currently do nothing. No supporting arguments are permitted. Sending any of these executive calls will cause core1 to return $X$ and $0$ via the Core1 Response Queue.

$0$ indicates the command was not accepted and $X$ identifies the invalid executive call that was sent.

### **Executive Call 32: Measure Motor Power Supply Voltage**

This call causes the motor power supply voltage to be measured and returned in millivolts. The supporting argument is ignored.

Sending this executive call will cause core1 to return $30$ and $X$ via the Core1 Response Queue where $X$ is the measured voltage in millivolts.

### **Executive Call 33: Set Static motor Power Supply Voltage**

This call modifies the core1 copy of the RAM variable value *static_motor_power_supply_voltage_mv*, which corresponds to fixing the motor power supply voltage to a pre-defined value rather than using the on-board voltage measurement circuit.

This executive call accepts a single supporting argument which is an integer corresponding to the motor power supply voltage in millivolts. 

If this variable is set to a positive number, it is used in place of the on-board voltage measurement circuit. If this variable is set to a negative number it is ignored.

After receiving this call, if the argument differs from the core1 copy of the *static_motor_power_supply_voltage_mv* RAM Variable, the core1 RAM variable copy of *static_motor_power_supply_voltage_mv* is modified to the input supporting argument.

### **Executive Call 34: RESERVED**

These executive calls currently do nothing. No supporting arguments are permitted. Sending any of these executive calls will cause core1 to return $X$ and $0$ via the Core1 Response Queue.

$0$ indicates the command was not accepted and $X$ identifies the invalid executive call that was sent.

### **Executive Call 35: Set Position in Counts**

This call manually adjusts the encoder quadrature counter. This executive call's supporting argument is an integer corresponding to the number of counts to adjust the quadrature counter to.

The maximum counts on the quadrature counter are dictated by the limits of a signed 32-bit integer, $\pm 2,147,483,647$.

If the core1 copy of the RAM Variable *simulated_servo_enable* is 1, then the simulated quadrature counter is modified, otherwise, the quadrature counter in the programmable io block that decodes the encoder signal is modified. Note that changing the quadrature counter does not change the desired state variable. Motion will occur if the servo is enabled and the desired state variable differs from the new quadrature position. 

### **Executive Call 36-37: RESERVED**

These executive calls currently do nothing. No supporting arguments are permitted. Sending any of these executive calls will cause core1 to return $X$ and $0$ via the Core1 Response Queue.

$0$ indicates the command was not accepted and $X$ identifies the invalid executive call that was sent.

### **Executive Call 38: Set Telemetry Reporting Mode**

This call modifies the core1 copy of the RAM Variable *telemetry_reporting_mode*, which determines the structured output returned for the purposes of tuning the controller and verifying axis output.

The following telemetry reporting modes are available

* Mode 0, Telemetry Reporting Off

* Mode 1, Time and Voltage Measurement

* Mode 2, Time, Actual Position

* Mode 3, Time, Desired Position, Actual Position, Control Voltage

Any telemetry mode other than 1, 2, or 3 is equivalent to 0.

After receiving this call, if the argument differs from the core1 copy of the core1 copy of the *telemetry_reporting_mode* RAM Variable, the core1 RAM variable copy of *telemetry_reporting_mode* is modified to the input supporting argument.

### **Executive Call 39: Set Telemetry Reporting Interval Multiplier**

This call modifies the core1 copy of the RAM Variable *telemetry_reporting_interval_multiplier*, which corresponds to the number of servo loops between each telemetry report back to core0. the Telemetry Reporting Interval Multiplier.

Sending any argument other than a positive number is equivalent to $1$.

After receiving this call, if the argument differs from the core1 copy of the core1 copy of the *telemetry_reporting_interval_multiplier* RAM Variable, the core1 RAM variable copy of *telemetry_reporting_interval_multiplier* is modified to the input supporting argument.

### **Executive Call 40-41: RESERVED**

These executive calls currently do nothing. No supporting arguments are permitted. Sending any of these executive calls will cause core1 to return $X$ and $0$ via the Core1 Response Queue.

$0$ indicates the command was not accepted and $X$ identifies the invalid executive call that was sent.

### **Executive Call 42: Set Error Voltage Limit**

This call modifies the core1 copy of the RAM variable *error_voltage_limit*, which sets the control voltage at which to halt the servo loop and respond with an error back to Core0.

This executive call accepts a single supporting argument which is an integer corresponding to the halting control voltage.

After receiving this call, if the argument differs from the core1 copy of the *error_voltage_limit* RAM Variable, core1 updates its own copy of *error_voltage_limit*  to the input supporting argument.

### **Executive Call 43: Set Counts Error Limit**

This call modifies the core1 copy of the RAM variable *error_counts_limit*, which sets the counts error at which to halt the servo loop and respond with an error back to Core0. This error limit is only applicable when the desired state variable is counts.

This executive call accepts a single supporting argument which is an integer corresponding to the halting counts error.

After receiving this call, if the argument differs from the core1 copy of the *error_counts_limit* RAM Variable, core1 updates its own copy of *error_counts_limit* to the input supporting argument.

### **Executive Calls 44: RESERVED**

These executive calls currently do nothing. No supporting arguments are permitted. Sending any of these executive calls will cause core1 to return $X$ and $0$ via the Core1 Response Queue.

$0$ indicates the command was not accepted and $X$ identifies the invalid executive call that was sent.

### **Executive Call 45: Set Counts Velocity Error Limit**

This call modifies the core1 copy of the RAM variable *error_counts_velocity_limit*, which sets the counts velocity error at which to halt the servo loop and respond with an error back to Core0.

This executive call accepts a single supporting argument which is an integer corresponding to the halting counts velocity error.

After receiving this call, if the argument differs from the core1 copy of the *error_counts_velocity_limit* RAM Variable, core1 updates its own copy of *error_counts_velocity_limit*  to the input supporting argument.

### **Executive Calls 46: RESERVED**

These executive calls currently do nothing. No supporting arguments are permitted. Sending any of these executive calls will cause core1 to return $X$ and $0$ via the Core1 Response Queue.

$0$ indicates the command was not accepted and $X$ identifies the invalid executive call that was sent.
