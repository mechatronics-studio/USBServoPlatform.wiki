## Startup

Upon startup, the current position is assumed to be $0$ and the hard coded RAM Variables are loaded. The servo is not enabled.

## Operation

As a first step after turn on, the host will send a short startup command sequence to configure the RAM variables for the application. The host then interacts with the device using the command structure specified in the USB Serial Communication Protocol section to accomplish the desired functions.



