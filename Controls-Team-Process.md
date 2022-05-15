# Workflow
1. Start with connection tables and documentation from Robot Design 
1. Determine necessary components and their location
1. Create Electrical Schematic Drawings: one for Power, another for Signal
   1. Derive Electrical system BOM
   1. Derive Electrical system Weight
1. Plan Manufacturing of component mounting and wiring harness
1. Integrate electrical system into Robot and with Software
1. Document what was built
   1. Enables easy troubleshooting and duplication for practice bot
   1. Assign names to wires in tables, drawings and label the wire using the labeler
Note: This workflow can adapt to pneumatic system 

# Mechanical Layout Constraints
* Allow space around components for wiring
* Create channels between major components for wiring
* Components should be away from motors and compressor (movement, heat)
* Eliminate sharp edges that chafe insulation
   * Use grommets or wiring harness or cable management
* Locate radio away from large metal parts; put in upper part of robot
   * Don’t create a Faraday cage
* Ensure components are easily accessible
   * Don’t want to disassemble the chassis to fix wire on a buried motor controller
   * Robot inspectors need to see the wiring and components

# Power Flow
* Minimize length of power wiring
* Give priority to minimizing lengths of connections carrying the highest currents:
   * Battery - Circuit Breaker - PDP | PDP  -  Motor Controllers
   * Locate motor controllers close to PDP
* Refer to Game Manual to determine wire sizes & colors
   * Battery, circuit breaker and PDP should use red and black: 6 AWG, or larger, wire
   * PDP and loads > 20 A should use red and black 12 AWG or 10 AWG wire
   * PDP and loads <= 20 A, or below should use red and black 18 AWG wire
# Construction Techniques - Best Practices
* Use the correct materials
* Use the correct tools for the task at hand
* Use the tools correctly
* Secure wires and tubing, with sufficient slack, to resist vibration and eliminate strain on connections
* Label wires, also label pneumatic circuits
* Verify the work, immediately after it is done is CRITICAL to your success on the playing field
   * The person doing the work checks their work, immediately
   * A second person checks the work afterward

# Definitions
* American Wire Gauge (AWG): Standardized wire size system where larger gauge numbers denote smaller wire diameters
* Controller Area Network (CAN) bus: a robust vehicle bus standard for micro-controllers and devices to communicate with each other. Denoted by using yellow & green wires between RoboRio, PDP, and PCM.
* Pulse Width Modulation (PWM): is a signal that is based on the "on-and-off" speed of a digital signal. The PWM signal is sent to the motor controller to control the speed of the motor
* RJ45, Ethernet & POE: a connector for Ethernet networking, a system for connecting computer systems to form a local area network, a method of supplying Power over Ethernet (POE) cables to the network equipment.

# Battery Management
* Do not use included hardware - DO USE #10 bolt and **nylock** nut 

# Battery Best Practices
1. Designate batteries by use
    > Identify batteries with the year in which the battery entered service, and a sequential number.
    > couple older/weaker batteries for prototyping, practicing, demonstration
    > best set aside ONLY for use at the competition
1. Use 12V power supply when debugging the RoboRio programming and not using the motors
   > add SB50 connectors to current power supply (about a 3A to 5A supply)
   > optionally invest in higher current supply: 10A Power Supply is about $20 
1. Track battery usage and state of charge (for competition batteries only)
   > Create software to run on the driver station to track the battery usage
   > Make use of Driver station and PDP logs for usage time (on, driving), voltage level, and current draw
   > maybe upload to GitHub 
1. Test batteries and track results


# Examples
See Resources slides


# Construction Techniques - Wires
* From FRC 2587 Electrical Layout and Construction Guidelines Rev. 04

# Construction Techniques - Crimping Wires
# Crimping - The good and the bad

# Goals 
* Use POE for Radio - More secure connection
* For simplicity and ease of stocking, we will work to reduce our stock to use 3 wire sizes plus PWM cables
   * Use 12 AWG for all power wiring (PDP to motor controllers/relays to motors)
   * Use 18 AWG wire in colors other than red and black for signal wires
   * Use 22 AWG wire for low current and signal circuits
* Use twisted pair or shielded cable for analog sensor connections to avoid electrical noise/interference
* Procure “gauged” or “automatic” wire strippers, and ratcheting crimpers
* Make a template for electrical system
* Create table of component specs
   * Size, Weight, Mounting hole sizes and positions
* View the battery voltage log after using robot: https://docs.wpilib.org/en/stable/docs/software/driverstation/driver-station-log-viewer.html#using-the-graph-display

# Multimeter Use
* TBD

# References
* http://cougartech.org/resources/Training/2-Components%20and%20FIRST%20System%20Structure/CTElect2-Electrical%20Design-Layout-Wiring.pdf
* [FRC 2587 Electrical Layout and Construction Guidelines Rev. 04](https://www.chiefdelphi.com/uploads/default/original/3X/8/2/8299f0e46fd5d51ae6feb5dd6a52d3363d0d28a0.pptx)