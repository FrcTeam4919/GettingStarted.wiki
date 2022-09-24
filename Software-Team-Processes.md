# Software Getting Started


#Pre-Season
For the software team, there are a few things we can do to prepare ourselves for the competition. To get started programming the robot, you will need to do the following:
1. Download and install the robot development environment. The detailed instructions from FIRST for installing the WPILib libraries and VSCode IDE can be found at: https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/wpilib-setup.html.
1. Download and install the github desktop version control system (VCS) client. Detailed instructions for setting up the Github Desktop Client can be found at https://help.github.com/en/desktop/getting-started-with-github-desktop/installing-github-desktop.

After all the software is installed, take a few minutes to complete the Github tutorial (https://guides.github.com/activities/hello-world/) to be familiar with Github.  If you are new to version control system (VCS) concept, you may want also to view the short (1 minute) youtube video:  “What is the difference between Git and GitHub?” at https://www.youtube.com/watch?v=xKVlZ3wFVKA&list=PL5-da3qGB5IBLMp7LtN8Nc3Efd4hJq0kD

The software team should watch the following vides on Robot Builder and Command-based robots (multi-part video series, watch in order):
* http://www.youtube.com/watch?v=k7PaYcjDEDc
* http://www.youtube.com/watch?v=1WLk1_Ye_U8
* http://www.youtube.com/watch?v=NU2Ok169km4
* http://www.youtube.com/watch?v=voleDDtwcfk
* http://www.youtube.com/watch?v=NquObtM1bXg
* http://www.youtube.com/watch?v=Y1GGCM2Re5Y

# Software Workflow During Build Season
* First create a repository in Github 
  ** Name t Robot_YEAR where YEAR is the 4 digit year. 
  ** It is easiest to create in github first. make sure to select Java type so GitHub adds a Java .gitignore
* Start off naming robot in RobotBuilder with Robot_YEAR where YEAR is the 4 digit year. It is easier if the name matches our GitHub naming scheme. Make sure the directory is set to the GitHub directory.
* When the robot design is settled enough, start mapping the robot's systems to software subsystems (nouns) and the robot's functions (verbs) to commands.
* Map the commands to Joystick buttons

## Remember the RobotBuilder Process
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