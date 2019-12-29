This is the practice assignment to programming team.

Please bring laptop to tomorrow's meeting, and take turns to drive CT2 and elevator. I'd like to see everyone's laptop being able to do that.

Meanwhile we need to move on to learn PID loops. PID can be used in drive train and elevators; now CT2 doesn't have encoder yet, however we do have a navX-MXP gyro, so we can get started right away with it to learn PID. Here are the key steps:

1. Install the navX-MXP unit: https://pdocs.kauailabs.com/navx-mxp/installation/. Easy!

2. Set up software: https://pdocs.kauailabs.com/navx-mxp/software/roborio-libraries/java/; if offline mode doesn't work, use online mode

3. Run _**DataMonitor**_ example project to verify the setup and see readings on smart dashboard. Details is at https://pdocs.kauailabs.com/navx-mxp/examples/. You should launch VS Code, then do File->Open Folder to open the "_DataMonitor_" folder identified according to the instruction in the link.

4. After (3) is done, the main effort will be to refactor _**RotateToAngle**_ example project to get it working for CT2. We need to do the refactoring based on our motor controllers (Talon) and drive mode (i.e. arcadeDrive). Main challenge will be PID tuning. Few references that may help:

* wpilib page on using PID control: https://wpilib.screenstepslive.com/s/currentCS/m/java/l/599721-operating-the-robot-with-feedback-from-sensors-pid-control

* wpilib page on PID tuning: https://wpilib.screenstepslive.com/s/currentCS/m/smartdashboard/l/255413-pid-tuning-with-smartdashboard

* Video A, PID tuning (also linked from above page): https://www.youtube.com/watch?v=yqD9iHiR3j8

* Video B, with PID controlled gyro turning: https://www.youtube.com/watch?v=_mKlRbapkXo

Note that the examples vary in having the drive train implementing either PIDOutput or PIDSubSystem, you may or may not need to refactor the example structure for testing; however eventually we should follow the standard pattern.

**New:** Creator of the above video (team 4795) has shared with us the spreadsheet in the video! See below:
https://github.com/team7587/Knowledge-Base/wiki/PID-Control-Simulation-Sheet
