# The Robot Development Environment
To get started programming the robot, you will need access to a computer with:
* the Oracle Java Development Kit (JDK) and
* the Eclipse integrated development environment (IDE). 
Eclipse will need to be the Java Developers version with the FRC plug‐ins for Eclipse (http://first.wpi.edu/FRC/roborio/release/eclipse/). The detailed instructions from FIRST for for setting up the development environment can be found at: http://wpilib.screenstepslive.com/s/4485/m/13809/l/145002-installing-eclipse-c-java. 

Team 4919 uses Github (https://github.com/FrcTeam4919) to manage the team’s code. Using github enables multiple developers to contribute, ensures the latest version of our code is available to our team, and meets the FIRST spirit of sharing with other teams. 
* To sign up at https://github.com/, you will need to enter your e-mail address, create a username, and create a password. 
* After creating your account, you should take a few minutes to complete the Github tutorial (https://guides.github.com/activities/hello-world/) to be familiar with Github. 
* Detailed instructions for setting up the Github Desktop Client can be found at https://help.github.com/desktop/guides/getting-started/setting-up-github-desktop/. 
* If you are new to the source code management (SCM) concept, you may want also to view the short (1 minute) youtube video: “What is the difference between Git and GitHub?” at https://www.youtube.com/watch?v=xKVlZ3wFVKA&list=PL5-da3qGB5IBLMp7LtN8Nc3Efd4hJq0kD

The software team should watch the following vides on Robot Builder and Command-based robots (multi-part video series, watch in order):

* http://www.youtube.com/watch?v=k7PaYcjDEDc
* http://www.youtube.com/watch?v=1WLk1_Ye_U8
* http://www.youtube.com/watch?v=NU2Ok169km4
* http://www.youtube.com/watch?v=voleDDtwcfk
* http://www.youtube.com/watch?v=NquObtM1bXg
* http://www.youtube.com/watch?v=Y1GGCM2Re5Y

# Your First Robot Program
You will create a Robot which has a left motor and a right motor to move. The Robot has a ball throwing mechanism with a single motor. The ball motor should be fully off until the operator triggers it to be fully on. The ball motor will be fully on only while the operator is triggering it. The operator needs to use a single joystick to move the robot. Arcade driving has been chosen to be used. The operator needs to move the elevator up and down.

* What subsystems need to be created?
* What Commands do you need?
* What Operator Interface elements are needed?

You have two Jaguar Motor Controllers, one Victor motor controller, and one Spike relay.

Steps:
* Create a GitHub repository in Github client. Make sure to select Java type so GitHub adds a .gitignore for Java files. Make note of the repository local directory.
* Start Eclipse and run RobotBuilder. Make sure the Eclipse Workspace directory (click MyRobot) is set to the GitHub directory. Also don't forget to enter the team number.
* Create Subsystems, Commands, and Operator Interfaces in Robot Builder. Name and configure the elements you placed. When you are done. save the file and export to Java. It is a good practice to close RobotBuilder so you don't get out of sync with your code.
* Import the project into eclipse. File->Import->General->Existing Project. Select the folder you set up for the GitHub.
* Add the Code to the Subsystems and the Commands
* Deploy to the Robot, Check network or use usb connection. 
* verify it works


When the robot design is settled enough, start mapping the robot's systems to software subsystems (nouns) and the robot's functions (verbs) to commands.
Map the commands to Joystick buttons


# Later (TBD)
* needs to move 5 feet forward in autonomous
* Relay or second motor
* Fork FRCTeam4919 Robot and add a feature
* It has an elevator mechanism with a single motor to go up and to go down. At the top of the elevator is a "top" switch, and at the bottom of the elevator is a "Bottom" switch. The "Top" switch is on when the elevator is fully at the top and the "Bottom" switch is on when the elevator is fully at the bottom. The elevator motor needs to stop when the elevator is fully at the or at the bottom.