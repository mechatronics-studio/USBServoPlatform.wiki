The below diagram helps to map the hierarchy of FW modules. 

```mermaid
graph LR;
    USB_Servo_Platform_App--->Core_Communication
    USB_Servo_Platform_App--->USB_Communication_Protocol
    USB_Communication_Protocol--->RAM_Variables_Core0
    Core_Communication--->RAM_Variables_Core1
    RAM_Variables_Core1--->Simulated_Servo_Motor
    RAM_Variables_Core1--->Closed_Loop_Servo_Controller
    Core_Communication--->Closed_Loop_Servo_Controller
    Core_Communication--->LED_Controller
    Core_Communication--->Simulated_Servo_Motor
```