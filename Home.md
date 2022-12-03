I started the USB Servo Platform because I feel that making small scale motion hardware (animatronics, robot arms, etc.) is far more expensive and complicated than it needs to be. As a mechatronics engineer and specialist in servo based robotics, I hope that this platform can help teach and empower the robotics community.

Stepper motors are the typical choice for entry-level motion control. While they provide a reasonable solution, they are open loop and their dynamic performance is poor compared to conventional servos.

Today's most accessible servo solutions are really not that accessible:
* All-in-one industrial solutions like Clearpath and Moog Animatic's SmartMotor provide a high power (100-1000W) integrated servo motor but are expensive ($250 for the lowest cost motor) and require additional low level hardware to interface and power the motor with. 
* ODrive provides a small form factor controller but remains extremely expensive ($230 for the controller alone) and utilizes proprietary firmware. Additional low level hardware is still required to interface to the controller.

While many vendors provide very capable high-end solutions, none of them fit into the vision I have for what 'desktop' robotics could be. Extremely cheap, low power motors (<30W) are surprisingly capable at performing a number of robotics tasks while speedy 32-bit microcontrollers with large suites of peripherals have become incredibly affordable (<$1) .

Each USB Servo Device consists of a torque generating decice (like a motor), a position sensor, and a motion processor. Multiple USB Motion Devices can be connected to a high level host device (laptop, desktop, single board computer, etc.) that issues commands and coordinates complex multi-axis motion. 

The USB Servo Platform has a simple goal; to make motion control as simple as plugging in power and USB. Open Source hardware, firmware, and software form the backbone of the platform and the MIT license permits for wide use and application with little restriction.

At this time, the USB Motion Platform exclusively supports brushed DC Motors with two channel incremental quadrature encoders. Support for future technology (brushless DC motors, absolute encoders, etc.) may come at a future time.
