The on-board LED serves as a status indicator for the state of the device. The LED is handled by Core1, which provides visual feedback to Core1's current state (which is otherwise invisible).
 
* LED OFF- The motion processor is offline or the FW is corrupted.
* LED SOLID ON- The motion processor is on and the control loop is currently disabled.
* LED BLINKING (1 sec interval)- The motion processor is on and the control loop is current enabled.