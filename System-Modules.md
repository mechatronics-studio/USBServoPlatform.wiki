A USB Servo Platform Device consists of several system modules. Some modules are fully internal to the main processor while others do not interface with the main processor at all. Modules that interact directly with the main processor are assigned to a particular computing core of the RP2040.

### [Simulated Servo Motor][simulated_servo_motor]

```mermaid
graph LR;
    RamVariables-->Core1
    Core1--->|dTs|Core1
```

In the event that one lacks USB Servo Platform hardware and has a Raspberry Pi Pico or if one is not ready to power their motor, the simulated servo motor serves as a tool for learning and development. The 2nd core of the RP2040 simulates a servo motor while providing identical interaction as though a real servo motor was being controlled.

### Physical Servo Motor

```mermaid
graph LR;
    MotorVoltageBus-->MotorDriver
    MotorDriver-->PhysicalMotor
    PhysicalMotor-->QuadratureDecoderPIO
    PWM-->MotorDriver
```

### [USB Serial Communication Protocol][communication_protocol]

```mermaid
graph LR;
    HostDevice-->Core0
    Core0-->HostDevice
```

All USB communication is channeled to/from Core0 which then channels information/commands as needed.

### [Closed Loop Servo Controller][closed_loop_controller]

```mermaid
graph LR;
    Core1-->|dTc|Core1
    DesiredStateVariable-->Core1
    CurrentStateVariable-->Core1
    RamVariables-->Core1
    Core1-->MotorDriver
```


This is the control loop that actually causes the physical or simulated motor to track a desired reference.

### [LED Status Indicator][led_status_indicator] - Core0 + GPIO

```mermaid
graph LR;
    ControllerStatus-->Core0
    MicroprocessorOnState-->Core0
    Core0-->LED
```

This indicator provides a quick visual indication of the device's state.

### Motor Source Voltage Measurement

```mermaid
graph LR;
    MotorVoltageBus-->VoltageDivider
    VoltageDivider-->AnalogtoDigitalConverter
    AnalogtoDigitalConverter-->Core1
```

This measurement is used to properly scale the control input to the motor controller. It is also utilized for feed forward and observer based functions.

### Quadrature Decoder

```mermaid
graph LR;
    PhysicalMotor-->QuadratureDecoderPIO
```

This functionality decodes a two channel incremental encoder signal from the motor. It utilizes programmable IO (PIO), a specialized state machine hardware block in the RP2040 to do so.

### Core Data Exchanger

```mermaid
graph LR;
    Core0---Core1
    Core0-->StateBuffer
    StateBuffer-->Core1
    
    Core1-->VoltageMeasurementBuffer
    VoltageMeasurementBuffer-->Core0
    
    Core0-->RamVariableBuffer
    RamVariableBuffer-->Core1
    VoltageMeasurementBuffer---RamVariableBuffer
```


### Simple Trajectory Generator

This functionality generates smooth trajectories from a high level motion command.

[simulated_servo_motor]: https://github.com/mechatronics-studio/USBServoPlatform/wiki/Simulated-Servo-Motor
[communication_protocol]: https://github.com/mechatronics-studio/USBServoPlatform/wiki/USB-Serial-Communication-Protocol
[closed_loop_controller]: https://github.com/mechatronics-studio/USBServoPlatform/wiki/Closed-Loop-Servo-Controller
[led_status_indicator]: https://github.com/mechatronics-studio/USBServoPlatform/wiki/LED-Status-Indicator