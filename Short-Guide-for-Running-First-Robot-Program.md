Here are a few steps focusing on getting up to speed on core robot code structure and create your first program to drive a motor.

1. Basic robot code structure. Though part of the RobotBuilder section, below page is a good summary of this topic.

[https://wpilib.screenstepslive.com/s/currentCS/m/robotbuilder/l/292704-robotbuilder-created-code](https://wpilib.screenstepslive.com/s/currentCS/m/robotbuilder/l/292704-robotbuilder-created-code)

2. Read this short API page of IterativeRobotBase, which explains the life-cycle of the methods within a robot class. Its subclass TimedRobot is now the recommended class for FRC robot code:

[http://first.wpi.edu/FRC/roborio/release/docs/java/edu/wpi/first/wpilibj/IterativeRobotBase.html](http://first.wpi.edu/FRC/roborio/release/docs/java/edu/wpi/first/wpilibj/IterativeRobotBase.html)

3. Read the API page of Command, which "is at the very core of the entire command framework". Be sure to read and understand thoroughly:

[http://first.wpi.edu/FRC/roborio/release/docs/java/edu/wpi/first/wpilibj/command/Command.html](http://first.wpi.edu/FRC/roborio/release/docs/java/edu/wpi/first/wpilibj/command/Command.html)

**TIP:** As you do the reading, generate the `GearsBot` example project in VS Code, study the code there to reinforce your understanding of the concepts.

Last but not least, we are using Victor SPX controller for our CIM motors on the drive train, here is the link to product specific information:

[https://www.vexrobotics.com/217-9191.html#Docs_&_Downloads](https://www.vexrobotics.com/217-9191.html#Docs_&_Downloads)
