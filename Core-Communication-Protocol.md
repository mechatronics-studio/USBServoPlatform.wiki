Core1 does not directly interface with the USB Serial Port and therefore cannot be directly addressed or commanded by the host. Instead, the host interacts with Core0 which then sends instructions to Core1 via a set of spinlocked queues. Core1 responds back to Core0 via a similar set of queues.

* Desired State Variable Queue- Used to transfer desired states from Core0 to Core1. 

* Telemetry Queue- Queue by which Core1 returns axis telemetry data to Core0.

* Core1 Command Queue- Queue by which Core0 sends general instructions to Core1.

* Core1 Response Queue- Queue by which Core1 sends responses back to Core0.

## Transferring Desired States to Core1

## Reporting Telemetry from Core1

## Command Transmission and Response Protocol



