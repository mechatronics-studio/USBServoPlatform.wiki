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