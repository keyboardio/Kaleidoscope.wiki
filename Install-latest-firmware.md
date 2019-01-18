<h4>Build the default firmware and install it on your Keyboard</h4>

This tutorial assumes that you have installed and configured the Arduino IDE according to [our instructions](Install-Arduino), and have already opened the Arduino IDE and connected your keyboard to your computer.

If you haven't yet gotten the Arduino IDE set up, take a few minutes [to do that now](Install-Arduino).

1. Open the Arduino IDE's "File" menu, and click on the "Examples" submenu. Scroll down to 'Model01-Firmware'

[](images/arduino-setup/select-model-01-firmware.png)

Arduino will open a new window with the firmware configuration sketch at the top with a white background above green "status message" bar, which is itself above a black message log section at the bottom, where you can see detailed logs about what Arduino's doing.

_**Note:**  Even if you're excited to start customizing your keyboard's firmware, we recommend installing the default firmware at least once before you start making changes. This will give you a chance to make sure that the firmware update process works._

2. Click on the check mark icon below "File" to build your firmware. 

[](images/arduino-setup/verify-model-01-firmware.png)

If the firmware builds ok, Arduino will report "Done Compiling" in the green status bar.

[](images/arduino-setup/verify-ok.png)

If something goes, wrong, the status bar will turn orange and contain an error message. Additionally, there may be text in the black message log with more details about the errors.  At this point, it may be helpful to expand the message log so that you can see a bit more about what's going on.


[](images/arduino-setup/verify-failed.png)

*Don't Panic. It's not your fault.*

If the error message doesn't make any sense to you, you have a few options for support:

[Getting Help](Getting-help)

3. Install your new firmware on your keyboard.

  Hold down the PROG key (in the upper left of the keyboard), and then, without releasing it, click on the "right arrow" button in the sketch window menu bar. This will start the firmware install.


[](images/arduino-setup/press-prog.png)
 
[](images/arduino-setup/upload-sketch.png)


   If it's successful, the Model 01's LED's will flash red across the board as the firmware is installed, and then the "LED" key will glow blue. 

On Windows, you may also see message "the device "Model 01 is undergoing additional configuration." 

If you have any trouble flashing your keyboard's firmware, check to see if the issue is addressed on the [Troubleshooting Firmware Upload Issues](Troubleshooting-Firmware-Upload-Issues) page.

   **Congratulations, you've just installed the latest firmware on your keyboard!**

Next step: [Edit a Keymap](Edit-a-keymap)
