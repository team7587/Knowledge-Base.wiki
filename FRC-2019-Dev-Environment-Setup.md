WPI has deprecated Eclipse and started pushing **Visual Studio Code** as the new standard IDE. WPILib site updated the instruction on following page:

[https://wpilib.screenstepslive.com/s/currentCS/m/getting_started/l/999999-installing-c-and-java-development-tools-for-frc](https://wpilib.screenstepslive.com/s/currentCS/m/getting_started/l/999999-installing-c-and-java-development-tools-for-frc)

A key improvement of the setup process this season is that a single "one-stop-shop" WPILib Installer replaces previous multi-step manual process, and takes care of all the software pieces needed for FRC programming.

Following is a summary of the steps to follow:

1. Go to [https://github.com/wpilibsuite/allwpilib/releases](https://github.com/wpilibsuite/allwpilib/releases), download either WPILibInstaller_Windows64-2019.1.1.zip (for 64-bit Windows) or WPILibInstaller_Windows32-2019.1.1.zip (for 32-bit Windows). To determine your Windows version, go to **Control Panel** and open **System**, look for "System type" field. The file is over 1 GB, it will take some time. Save the downloaded file to a local folder.

2. The downloaded zip file contains only a single file with same name but .exe file extension, extract it to a the same folder, double-click it to start the installation. To extract the file, right-click it and choose 'Extract All'.

3. The installer will initially have the two checkboxes "Visual Studio Code" and "Visual Studio Code Extensions" disabled (see below). You need to click "Select/Download VS Code" button to download it first. The downloaded file is **OfflineVsCodeFiles-1.30.1.zip** and will be placed in the same folder as the installer. Leave it there and don't open it.

![WPILib Installer Initial](https://raw.githubusercontent.com/team7587/FRC2019/master/resources/img/wpilib-install-start.PNG)

4. Go back to WPILib Installer and check the two Visual Studio Code checkboxes.

5. Click "Execute Install". After it's done, you'll see below three icons placed on the desktop.

6. Launch FRC VS Code 2019, type Ctrl+Shift+P, on the command pallet type "WPILIb" and you should see a list of WPILib commands show up.

