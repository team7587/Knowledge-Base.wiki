Welcome to the programming sub-team of Team7587!

Following is a short list of activities that we recommend for Java sub-team members to learn the basics of FRC robotics programming.

First thing first, bookmark this website:
**FRC 2018 Control System** [https://wpilib.screenstepslive.com/s/currentCS](https://wpilib.screenstepslive.com/s/currentCS)

WPI (Worcester Polytechnic Institute) is the owner of WPILib, a collection of tools, libraries and development guides that allow FRC teams write software for their robots. This website is the main source of technical information on software component and programming (Java & C++) as of 2018 season, which is not expected to change much this year.

### Essential Readings
1. [FRC Control System Hardware Overview](https://wpilib.screenstepslive.com/s/currentCS/m/getting_started/l/599672-frc-control-system-hardware-overview) - it's necessary to know the key hardware components so we understand the context of our code (i.e. what code is for which hardware part).
2. [FRC Software Component Overview](https://wpilib.screenstepslive.com/s/currentCS/m/getting_started/l/144981-frc-software-component-overview) - learn about supported OS, programming language, IDE, and essential monitoring & testing tools.

### Learn FRC Programming
While there are many specific software components needed to operate a robot (such as National Instrument LabView Driver Station), those are not the focus at the moment, instead you should focus on doing following:

**Set up IDE**<br>
At this point the only key software needed is the IDE (Integrated Development Environment). For Java, **Eclipse** has been the supported IDE as of 2018; for 2019, WPI is introducing **VS Code** (Visual Studio Code). You can choose either one:

* [Installing Eclipse](https://wpilib.screenstepslive.com/s/currentCS/m/getting_started/l/599679-installing-eclipse-c-java): including FRC Plugins, which installs WPILib libraries and tools.

* [Installing VS Code](https://wpilib.screenstepslive.com/s/currentCS/m/79833/l/932382-installing-vs-code): including VS Code, Java extension pack, WPILib VS Code extension (equivalent of Java WPILib libs).

**Understand the Basics**<br>
How does the Java code of a robot look like? Learn about the basic structure and pattern of a typical robot program by studying the chapter [FRC Java Programming](https://wpilib.screenstepslive.com/s/currentCS/m/java). Expand the menu item "Command based programming" on the left to see sub-topics:

Of the 14 topics, the first few are particularly important, they cover basic concept behind a robot program, robot project structure, subsystems & commands etc. Be sure to read through these important topics.

<img src="https://raw.githubusercontent.com/team7587/FRC2019/master/resources/img/frcprogramming1.png" alt="FRC Java Programming" width="700">

<br>The article [Choosing a Base Class](https://wpilib.screenstepslive.com/s/currentCS/m/java/l/599697-choosing-a-base-class) is also worth reading to understand base robot coding patterns.

**Study the Sample: GearsBot**<br>
One of the most valuable tools on WPILib is a fully functional sample program called GearsBot. Just create generate it from your chosen IDE and go through it as you read the above topics. Pay attention on how subsystems interact with commands.

**Watch YouTube Videos**<br>
There are tons of FRC videos out there, you may start with below few good ones:

* [GearsBot Show & Tell](https://www.youtube.com/user/BradAMiller/videos). Watch the first 6 videos and watch the coding process of GearsBot program, plus the robot demo.
* [FRC Java Programming Tutorial](https://www.youtube.com/watch?v=b3buDnD8vWc&list=PLUSdSy9CkwBIiISFMa_ThWmtFCKtYLUE_). Watch part 1~3 for the basics.
* [FRC Command Based Programming - DriveTrain](https://www.youtube.com/watch?v=t-otjytqzCw)

**Hands on Keyboard!**<br>
The only way to learn effectively (and quickly) is to get your hands (dirty) on keyboard. As you study the GearsBot sample program, follow the steps in the FRC Java Programming chapter by typing out all the GearsBot code, fix any errors and build it.

And as you move further along into coding, always keep the API documentation handy:
[FRC Java WPILib API Documentation](http://first.wpi.edu/FRC/roborio/release/docs/java/)

**RobotBuilder**<br>
WPILib offers this tool for those new to robotics programming to get started quickly. The tool is essentially a code generator, it has its own interface, relatively easy to learn. Read the chapter [RobotBuilder](https://wpilib.screenstepslive.com/s/currentCS/m/robotbuilder) and follow the steps along to create your baseline code, then generate the Java project which can be imported into Eclipse.

**Note** This tool is <u>not</u> meant for replacing your IDE, which is where you should work on your code. It only creates a skeleton. You must add your own code afterwards in order to create a fully functional robot program.



