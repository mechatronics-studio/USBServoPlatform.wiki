Core1 does not directly interface with the USB Serial Port and therefore cannot be directly addressed or commanded by the host. Instead, the host interacts with Core0 which then sends instructions to Core1 via a set of spinlocked queues. Core1 responds back to Core0 via a similar set of queues.

* Desired State Variable Queue- Used to transfer desired states from Core0 to Core1. 

* Telemetry Queue- Queue by which Core1 returns axis telemetry data to Core0.

* Core1 Command Queue- Queue by which Core0 sends general instructions to Core1.

* Core1 Response Queue- Queue by which Core1 sends responses back to Core0.

## Transferring Desired States to Core1

## Reporting Telemetry from Core1

## Core General Communication Transmission and Response Protocol

* Commands are structured in two parts, an executive call followed by supporting inputs. All supporting inputs are integers.

* All executive calls are integers and interpreted in a switch/case jump table.

* Executive call numbers are intended to parallel executive calls made over USB.

* After carrying out each instruction sent by Core0, Core1 responds back with the executive call followed by a $1$, verifying that the call was received and executed.

* All executive calls are processed and performed in the order they are received.

## Executive Call Table of Contents

[Executive Call 0-5 RESERVED]()

[Executive Call 6: Set Servo Enable]()

[Executive Call 7: Set Servo Loop Interval]()

[Executive Call 8: Set Desired State Variable Update Interval Multiplier]()

[Executive Call 9: Set Motion Control Mode]()

[Executive Call 10: Set Proportional Gain]()

[Executive Call 11: Set Derivative Gain]()

[Executive Call 12: Set Integral Gain]()

[Executive Call 13-15: RESERVED]()

[Executive Call 16: Deadhead Home Servo Blocking]()

[Executive Call 17: Set/Get Deadhead Home Voltage Limit]()

[Executive Call 18: Set/Get Deadhead Home Timeout]()

[Executive Call 19-20: RESERVED]()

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
