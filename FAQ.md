## *Why not use USB Power Delivery instead of a separate power source?*

Even though USB Power Delivery can deliver the voltages and current to power a motor, it is a complex protocol that requires devices to negotiate with sources (wall bricks, laptops, etc.). Few computational devices are equipped to power a motor while power bricks are not able to provide data to the controller, which would require a chain of devices on the host USB side. The user would also need to ensure that their USB-C cable has sufficient current carrying capacity and the design would need to more proactively maintain parity with the latest USB Power Delivery standards. At this time, it makes more sense to provide flexibility and simplicity with two separate cables (power and data) than to combine them into one.

## *Why use the MIT License?*

The MIT License keeps USB Servo Platform widely available and open for use. I hope this will encourage its adoption and improvement.

## *Is this platform secure? Is it safe?*

The platform is safe and secure in the sense that once you understand its weaknesses it can be used safely and securely. The RP2040 device runs a firmware program stored on an off board flash chip which can be easily read and sabotaged. USB Communication occurs over an unencrypted communication line. The host is most typically a regular computer which can be subject to reboots and viruses. Power is provided over a simple voltage bus that can be unplugged or tampered with.
    
You should assume that any physical or digital access by malicious individuals compromises the integrity of whatever machine was built using USB Servo Platform Devices. The only method of ensuring security is to construct a physically isolated system that has no possible routes of communication to the outside world.
    
As they are not safety rated, USB Servo Platform Devices have many single point failure modes and should NEVER be used in safety critical applications. 

This section is not meant to scare you away, only inform. You must evaluate the suitability of USB Servo Platform Devices for your own application. Be realistic about how attractive your creation will be to malicious actors. Some examples of poor applications include a company who's products are accessible and subject to tampering or an industrial company that needs safety critical equipment.
    
For many, USB Servo Platform Devices will be a wonderfully simple addition to their toolkit and even for applications in which USB Motion Devices would be inappropriate in the end product, they can serve as a powerful prototyping tool.