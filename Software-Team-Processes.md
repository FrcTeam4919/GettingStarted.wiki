# Software Processes During Build
* First create a repository in Github named Robot_YEAR where YEAR is the 4 digit year. It is easiest to create in github first. make sure to select Java type so GitHub adds a Java .gitignore
* Start off naming robot in RobotBuilder with Robot_YEAR where YEAR is the 4 digit year. It is easier if the name matches our GitHub naming scheme. Make sure the directory is set to the GitHub directory.
* When the robot design is settled enough, start mapping the robot's systems to software subsystems (nouns) and the robot's functions (verbs) to commands.
* Map the commands to Joystick buttons

# Remember the RobotBuilder Process
* Create subsystems and commands
* Export to Java
* edit the subsystem code to add the functions calls necessary to match the commands
* edit the command code to add the corresponding subsystem function calls

# During Competition
The software team need to have a strategy and plan for last minute updates and making changes during competition

*  How will the new code get onto the robot?
*  list of  cables, computers, routers, etc. need to be brought to the competition.
*  prepare written test steps to verify the software works as intened with the robot.
* How will code changes be managed on competition prep-day?  
* Are we going to have multiple people working on code or single?  
* How are we going to manage the code base?  
* What type of network connectivity is required to exchange code?

The plan for software work at the competition will need to be coordinated all teammates be wanting access to the robot for driving practice, and for modifying the mechanical, electrical, and pneumatic components.

# Future capability development
(in no priority order)
* Operator Console with MSP430
* Learn/practice PID with elevator mechanism 
* Vision processing 
* Prototype motor controller with Leonardo
* Learn/practice Smart Dashboard