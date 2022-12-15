A USB Servo Platform Device consists of a torque generating device (like a motor), a position sensor, and a motion processor. Multiple USB Servo Platform Devices can be connected to a high level host device (laptop, desktop, single board computer, etc.) that issues commands and coordinates complex multi-axis motion. 

## External USB Motion Device Connections

Power is provided by a simple barrel connector (5.5 OD x 2.6 ID) while data is provided by a USB 1.1 (Full Speed) serviced by a USB C connector.

Using a barrel connector for power provides a high amount of flexibility with regards to the power source for the motor. Cheap DC supplies, variable power supplies, and even batteries are simple to wire.

USB-C connectors are reversible and the ubiquitous standard for modern data transfer. 

## Computational Hardware

Due to its speed, peripheral selection, affordability, availability, and accessible SDK, the RP2040 processor from the Raspberry PI Foundation is a natural choice. The following hardware features of the RP2040 make it well suited for this application:

1. 133 Mhz, dual core for task distribution
2. Programmable IO for quadrature decoding
3. USB Full Speed Built-In
4. 256k ram, large for a processor in this market position
5. A well-documented c build platform with community use
6. Highly optimized hardware for integer operations
7. Highly optimized software floating point libraries

Core0 of the RP2040 is assigned to executive functions, namely USB Communication and trajectory planning. 

Core1 of the RP2040 is assigned to updating the main servo control loop, solving a fixed time differential equation of a simulated servo motor, and passing servo control diagnostics data back to Core0.

  - Schematics and Layout
  - Motion Processor
  - External Connections
  - Motor Driver
  - Voltage Measurement
  - Quadrature Encoder
  - Motor
  - LED