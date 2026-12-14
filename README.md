# Atari+ Firmware Update Tools for macOS

This is the public binary releases repository for the custom Atari+ firmware update tools for macOS.  These tools allow modern macOS users to update their Atari+ game consoles with the latest firmware.  This software is designed to install identical firmware to that provided by the available Windows update tools without requiring a Windows computer.  The software will also backup and restore any user save data (High Score Cart, SaveKey) during the update procedure.  These save data features will still need to be re-enabled after the update.

**Other Versions:**

[Atari+ Firmware Update Tool for Linux](https://github.com/lightsixer/Atari-Plus-Update-Tools-for-Linux)

[Atari+ Firmware Custom Update Tool for Windows](https://github.com/lightsixer/Atari-Plus-Update-Tools-for-Windows)

You can read this software's license terms [HERE](https://github.com/lightsixer/Atari-Plus-Update-Tools-for-macOS/tree/main?tab=License-1-ov-file)


**DISCLAIMER:** *This software is considered beta and is experimental.  While effort has been made to ensure the software is reasonably correct, robust and responsive, it may still contain bugs or may not be fully hardened for all unanticipated issues and failures.  You assume some risk using this software to update your Atari+ console, including potential data loss or an inoperable console device.*

The Mac build of the Atari+ Update Tool is distributed as a standard disk image containing a notarized app bundle that is easy to install and run on modern macOS.  The build uses universal binaries and should run on both Apple Silicon and Intel-based Mac hardware.  However it requires at least macOS 11 (Big Sur).  The app comes in Atari 7800+ and Atari 2600+ Pac-Man Edition versions.  

**NOTE:** *No update tool is provided for the original Atari 2600+ on macOS, due to an incompatibility between the 2600+ Dumper chip and macOS.*

For older/unsupported Intel Mac computers, you may be able to try using the Linux-based bootable Live USB image:

[Atari+ Firmware Update Tool Live USB](https://github.com/lightsixer/Atari-Plus-Update-Tools-for-Linux/tree/main#live-usb)

## Table of Contents
* [Installation](#installing-and-running-the-app)
* [Jump to 7800+ Update Instructions](#updating-the-atari-7800)
* [Jump to 2600+ Pac-Man Edition Update Instructions](#updating-the-atari-2600-pac-man-edition)

### Installing and Running the App ###

Installation is simple.  Open the downloaded disk image (.dmg) file.  Drag and drop the Update Tool app to the Applications folder.  

![DMG Install](img/dmg.jpg)

You should now be able to find and launch the update tool in Launchpad or in your Applications folder.

## Performing firmware updates with the Atari+ Update Tool for macOS ##

Similar to the Windows procedure, the firmware update process on macOS occurs in two steps: updating the cartridge Dumper, and updating the Emulator.  You will need to power the device on and off during this process using specific button or switch combinations.  

You will need a good USB cable to successfully perform the firmware update of your Atari+ console.  Some cables are better than others, and some cables may work for one part of the process but not the other.  Good quality braided shielded USB cables are available inexpensively from multiple sources.

**NOTE:** *The update tool software uses USB hotplug detection and will let you know when it sees your device via messages, UI color changes, and enabling the Update button.  If you are following the correct procedure but the software is not seeing your device, suspect the USB cable and try a different one.*

**NOTE:** *This software only performs firmware updates in a fixed sequence (Dumper, then Emulator/System).  However, prior to updating the Dumper firmware you may follow the procedure described below to connect the emulator System in order to test detection with your USB cable.  The messages view will indicate if the System device is visible and detected, but you still won't be able to update the System firmware until you perform the Dumper update first.  In some cases even though the device is detected the update may still subsequently fail with some cables if they are not suitable.*

Connect your Atari+ console to your computer via USB, ensuring the USB cable is fully inserted at both ends for good contact.  Run the App bundle appropriate for your device and follow the procedure for your specific console version.

---

### Updating the Atari 7800+ ###

You will see a screen instructing you how to connect the Dumper for updating.

![Connect Dumper Screen](img/screen-7800-01.jpg)

Hold down the *Select* button and press the *Power* button.  Continue holding the *Select* button (for about 3-5 seconds) until the UI detects the Dumper device.  You will see updated messages and the Notification bar will turn green.  The Update button will also now be enabled.  You can now release the *Select* button.  If the software does not detect your console, check the USB cable, connection or try a different cable.

![Console Dumper Connect](img/console-7800-01.jpg)

**NOTE:** *If you are using a MacBook you will be prompted at times to allow a new USB device to connect.  You must click Allow to proceed, and depending on which step you are on, you will need to do so within a few seconds to avoid connection timeouts.*

![Allow USB Prompt](img/allow-usb.jpg)

Connection success:

![Dumper Connected Screen](img/screen-7800-02.jpg)

To update the Dumper, click the green Update button.  The process only takes a few seconds and you should see visible progress via the blue progress bar.  Upon successful Dumper update, a popup will instruct you to Power off the console.  Turn off your console now.

![Dumper Success - Power Off Console](img/screen-7800-03.jpg)

The Notification bar will turn Yellow and the Update button will again be disabled.  Similar to the initial screen for updating the Dumper, you will now see a screen instructing you how to connect the main System for updating the Emulator.

![Connect System Screen](img/screen-7800-04.jpg)

Hold down the *Reset* button and press the *Power* button.  Continue holding the *Reset* button (for about 3-5 seconds) until the UI detects the System device.  You will see updated messages and the Notification bar will turn green.  The Update button will again be enabled.  You can now release the *Reset* button.  If the software does not detect your console, check the USB cable or try a different one.  

![Console System Connect](img/console-7800-02.jpg)

Connection success:

![System Connected Screen](img/screen-7800-05.jpg)

To update the System, click the green Update button.  The process will take a minute or two, and you will see activity output in the messages view and progress via the blue progress bar.  Upon successful System update the Notification bar will turn green with a success message.  At this point the firmware upgrade is complete.  You may power off and disconnect the device.

![System Success Screen](img/screen-7800-06.jpg)

The Update button becomes a blue "Update Again" button.  Generally you may now simply exit the program, by pressing Cmd-Q, or using the red window close (X) decoration.  The application is designed to actively prevent you from closing it during critical firmware write operations, but should be responsive to exit signals otherwise.

The "Update Again" button may also appear if the update procedure fails for some reason, and you should see error text in the messages view and a red Notification bar indicating a failure.

---

### Updating the Atari 2600+ Pac-Man Edition ###

You will see a screen instructing you how to connect the Dumper for updating.

![Connect Dumper Screen](img/screen-PME-01.jpg)

**Make sure the TV Type switch is set to B&W.**  Hold down the *Select* switch and flip the *Power* switch on.  Continue holding the *Select* switch (for about 3-5 seconds) until the UI detects the Dumper device.  You will see updated messages and the Notification bar will turn green.  The Update button will also now be enabled.  You can now release the *Select* switch.  If the software does not detect your console, check the USB cable, connection or try a different cable.

![Console Dumper Connect](img/console-PME-01.jpg)

**NOTE:** *If you are using a MacBook you will be prompted at times to allow a new USB device to connect.  You must click Allow to proceed, and depending on which step you are on, you will need to do so within a few seconds to avoid timeouts.*

![Allow USB Prompt](img/allow-usb.jpg)

Connection success:

![Dumper Connected Screen](img/screen-PME-02.jpg)

To update the Dumper, click the green Update button.  The process only takes a few seconds and you should see visible progress via the blue progress bar.  Upon successful Dumper update, a popup will instruct you to Power off the console.  Turn off your console now.

![Dumper Success - Power Off Console](img/screen-PME-03.jpg)

The Notification bar will turn Yellow and the Update button will again be disabled.  Similar to the initial screen for updating the Dumper, you will now see a screen instructing you how to connect the main System for updating the Emulator.

![Connect System Screen](img/screen-PME-04.jpg)

**Now change the TV Type switch to Color.**  Hold down the *Reset* switch and flip the *Power* switch on.  Continue holding the *Reset* switch (for about 3-5 seconds) until the UI detects the System device.  You will see updated messages and the Notification bar will turn green.  The Update button will again be enabled.  You can now release the *Reset* switch.  If the software does not detect your console, check the USB cable or try a different cable.  

![Console System Connect](img/console-PME-02.jpg)

Connection success:

![System Connected Screen](img/screen-PME-05.jpg)

To update the System, click the green Update button.  The process will take a minute or two, and you will see activity output in the messages view and progress via the blue progress bar.  Upon successful System update the Notification bar will turn green with a success message.  At this point the firmware upgrade is complete.  You may power off and disconnect the device.

![System Success Screen](img/screen-PME-06.jpg)

The Update button becomes a blue "Update Again" button.  Generally you may now simply exit the program, by pressing Cmd-Q, or using the red window close (X) decoration.  The application is designed to actively prevent you from closing it during critical firmware write operations, but should be responsive to exit signals otherwise.

The "Update Again" button may also appear if the update procedure fails for some reason, and you should see error text in the messages view and a red Notification bar indicating a failure.

---

*Images and text Copyright &copy; 2026 by lightsixer.*

*Mac&reg; and macOS&reg; are trademarks of Apple Inc.*

*Atari&reg; and the Atari logo are trademarks of Atari Interactive, Inc.*

*Pac-Man&reg; and the Pac-Man logo are trademarks of Bandai Namco Entertainment Inc.*

*All other trademarks are the property of their respective owners.*

