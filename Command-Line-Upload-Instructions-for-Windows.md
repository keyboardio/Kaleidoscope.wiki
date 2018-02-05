While the mitigation suggestions for time out issues presented on the [Troubleshooting Firmware Upload Issues](Troubleshooting-Firmware-Upload-Issues.md) page work most of the time, an alternative and almost surefire way to deal with the timing issue is to upload the firmware via the command line. This breaks the _Upload_ process into two distinct steps -- creating the binary and then uploading it -- rather than a single combined process.

_If it proves out that people need to use this process frequently, the community is hoping to put together a PowerShell script that will make this process much simpler. In the meantime, this more manual process works._

Once you work through this process, you should only ever need to do [Part 3: Execute the Command](). You will only need to update the command if the location of where you are storing your Sketch changes, or you need to use a new version of the `avrdude` program.

## Prerequisite: Determine Bootloader COM Port

You need to know the COM of the Bootloader. **Do not confuse this with the COM port of the Keyboardio Model 01 itself.** See the [Verify Bootloader Driver Installation or Determine its COM Port](Installing-USB-Driver-on-Windows.md#verify-bootloader-driver-installation-or-determine-its-com-port) instructions on how to detemine the Bootloader's COM port.

## Part 1: Create the Binary

1. If you are using the Example sketch, you will need to first Save a copy of it. Go to _File > Save As_ to do such. 
2. In the Arduino IDE, go the menu and select _Sketch > Export compiled Binary_. This will compile and save the sketch binary to your Sketch's "Sketch Folder" or "Sketch Directory". You can open that directory from the menu by selecting, depending on your operating system either _Sketch > Show Sketch Folder_. 
3. Inside the _Sketch Directory_ will be a `{SketchName}.ino.model01.hex` file, For example, if your sketch is named `My-Model01-Firmware`, there will be a file named `My-Model01-Firmware.ino.model01.hex`. There may also be a file with `with_bootloader` in the name. We can ignore this one. 
4. Copy the full path to the `.ino.model01.hex` file and save in a [Plain Text](https://en.wikipedia.org/wiki/Text_editor) file (using Notepad for example). An example path would be:
      ```
      C:\Users\UserName\Documents\Arduino\My-Model01-Firmware\My-Model01-Firmware.ino.model01.hex
      ```



## Part 2: Create the Command to Use

In the examples below, `UserName` is used as a generic name. In your case it will be the actual user name you have on your computer. Similarly the examples use a sketch named `My-Model01-Firmware`. This will vary depending on what you named your sketch when you saved it.

For those unfamiliar with using command line commands, here is a quick tutorial. Command line commands use what are called switches. They are single case sensitive values that are proceeded by a dash `-` For example the switch `-v` turns on verbose output. Some switches take arguments. These are entered immediately after the switch without a space. For example, giving the `-P` (for port) switch an argument of `COM6` results in `-PCOM6`. Spaces separate switches. So combing the precious two examples we would have `-v -PCOM6`. Because spaces separate switches, an argument cannot contain spaces unless it is quoted. So if we want to pass the value `Charlie Brown` to the example name switch `-N`, we would write `-N"Charlie Brown"`. The instructions below will walk you through creating the command we need. As part of that, it will be quoting some arguments to some of the switches.

There are two options on how yuo can create the command. Either should work.

### Option 1: Copy the command from upload output
1. Be sure that Verbose Output is turned on for the Upload process. See [Turn on Verbose Upload Output](Troubleshooting-Firmware-Upload-Issues.md#turn-on-verbose-upload-output)
2. Run the _Upload_ process from the Arduino IDE (It's ok is this step fails. We just need to copy a line from the output.)
3. After the process completes, scroll through the output. After a series of lines that read similar to `PORTS {COM1, COM7, } / {COM1, COM7, } => {}` (the port values may differ) will be a long line that is the command used to do the upload. It will look _similar_ to this:
    ```
    C:\Users\UserName\AppData\Local\Arduino15\packages\arduino\tools\avrdude\6.3.0-arduino9/bin/avrdude -CC:\Users\UserName\AppData\Local\Arduino15\packages\arduino\tools\avrdude\6.3.0-arduino9/etc/avrdude.conf -v -patmega32u4 -cavr109 -PCOM7 -b57600 -D -Uflash:w:C:\Users\UserName\AppData\Local\Temp\arduino_build_313920/My-Model01-Firmware.ino.hex:i 
    ```
    We will be cleaning that up a bit.
4. Select the full command from your output (being sure to scroll to the right) and copy it.
5. Open a [Plain Text](https://en.wikipedia.org/wiki/Text_editor) editor such as Notepad (or EditPad, Notepad++, UltraEdit, etc.) Do _not_ use a Word processor or other rich text editor like Word.
6. Paste the command you copied into Notepad.
7. From the menu, Select _Edi > Replace_. Enter a forward slash `/` in the "Find" field and an backslash '\\' in the "Replace" field. Then click "Replace All".
8. The Initial portion of the command line is the program, `avrdude` that executes. Edit it so that the full path is inside double quotes `"`. So this:
      ```
      C:\Users\UserName\AppData\Local\Arduino15\packages\arduino\tools\avrdude\6.3.0-arduino9\bin\avrdude
      ```
      will become this
      ```
      "C:\Users\UserName\AppData\Local\Arduino15\packages\arduino\tools\avrdude\6.3.0-arduino9\bin\avrdude"
      ```
      Keeping in mind your actual path may vary some (including having your actual username rather than `UserName`)
9. Next we want to quote the path to the `avrdude.conf` file that is passed into the `-C` switch. We want an opening quote after the `-C` switch before the path, and a closing quote at the end of the path. So this:
      ```
      -CC:\Users\UserName\AppData\Local\Arduino15\packages\arduino\tools\avrdude\6.3.0-arduino9\etc\avrdude.conf
      ```
      is changed to 
      ```
      -C"C:\Users\UserName\AppData\Local\Arduino15\packages\arduino\tools\avrdude\6.3.0-arduino9\etc\avrdude.conf"
      ```
10. The next thing we need to do is to change the COM port. The value in the command may either be that of the "Keyboardio Model 01" (most likely), or the value of the "Keyboardio Model 01 Bootloader", or simply the bootloader. In the [Prerequisite](#prerequisite-determine-bootloader-com-port) section above, you determined the COM port for the bootloader. Edit the command;s `-P` swtch so that it has the COM port of the Bootloader. In this example, the Keyboardio Model 01 is on COM7 and the Bootloader is on COM6. So we change `PCOM7` to `-PCOM6`.
11. The final switch, `-U`, and its argument is a little different in the syntax it uses.  In addition to a path, it contains some other values delimited with a colon `:`. We are simply going ot quote the full argument in case the path contains spaces. So this:
      ```
      -Uflash:w:C:\Users\UserName\AppData\Local\Temp\arduino_build_313920\My-Model01-Firmware.ino.hex:i
      ```
      will become this:
      ```
      -U"flash:w:C:\Users\UserName\AppData\Local\Temp\arduino_build_313920\My-Model01-Firmware.ino.hex:i"
      ```
12. You will notice the `-U` argument contains a path to a temporary file. The Arduino IDE puts its build binary files in a temporary directory. This is fine to use as is, but it will change every time you restart the Arduino IDE because the temporary directory used, `arduino_build_313920` in this example, will be different the next time the Arduino IDE is restarted. Thus the path would need to be updated. Instead, we are going to use the binary we created in the [Part 1: Create the Binary](#part-1-create-the-binary). Replace the path to the hex file in the temporary directory to the path you created in the part 1. The Path will likely start with `C:\`. Be careful to not remove/overwrite the `flash:w:` before the path value or the `:i"` at the end of it. So this:
      ```
      -U"flash:w:C:\Users\UserName\AppData\Local\Temp\arduino_build_313920\My-Model01-Firmware.ino.hex:i"
      ```
      will become something like this:
      ```
      -U"flash:w:C:\Users\UserName\Documents\Arduino\My-Model01-Firmware\My-Model01-Firmware.ino.model01.hex:i"
      ```
13. After all the edits, you should have changed the copied command from something like this:
    ```
    C:\Users\UserName\AppData\Local\Arduino15\packages\arduino\tools\avrdude\6.3.0-arduino9/bin/avrdude -CC:\Users\UserName\AppData\Local\Arduino15\packages\arduino\tools\avrdude\6.3.0-arduino9/etc/avrdude.conf -v -patmega32u4 -cavr109 -PCOM7 -b57600 -D -Uflash:w:C:\Users\UserName\AppData\Local\Temp\arduino_build_313920/My-Model01-Firmware.ino.hex:i
    ```
    to something like this:
    ```
    "C:\Users\UserName\AppData\Local\Arduino15\packages\arduino\tools\avrdude\6.3.0-arduino9\bin\avrdude" -C"C:\Users\UserName\AppData\Local\Arduino15\packages\arduino\tools\avrdude\6.3.0-arduino9\etc\avrdude.conf" -v -patmega32u4 -cavr109 -PCOM6 -b57600 -D -U"flash:w:C:\Users\UserName\Documents\Arduino\My-Model01-Firmware\My-Model01-Firmware.ino.model01.hex:i"
    ```
14. Double check your command carefully.
15. Use _File > Save As_ in Notepad to this command somewhere.
16. You can now proceed to [Part 3: Execute the Command](#part-3-execute-the-command) below.


### Option 2: Create the Command From Scratch


As a point of reference, the finally command will look something like this. It will vary slightly based on your system.
```
"C:\Users\UserName\AppData\Local\Arduino15\packages\arduino\tools\avrdude\6.3.0-arduino9\bin\avrdude" -C"C:\Users\UserName\AppData\Local\Arduino15\packages\arduino\tools\avrdude\6.3.0-arduino9\etc\avrdude.conf" -v -patmega32u4 -cavr109 -PCOM6 -b57600 -D -U"flash:w:C:\Users\UserName\Documents\Arduino\My-Model01-Firmware\My-Model01-Firmware.ino.model01.hex:i"
```

1. Use the Search field in the Start Menu to search for `%LOCALAPPDATA%\Arduino15\packages\arduino\tools\avrdude`. This will the target directory in Windows Explorer.
      - If the directory is not found, try searching for just the `%LOCALAPPDATA%` directory and look for an Arduino directory. If it, or the packages directory within it, is missing, you need to  install the Keyboardio board in the Board Manager as outlined in [Step Two](Install-Arduino-support-on-Windows#step-two-install-support-for-your-keyboard-into-the-ide) of the Arduino Installation Guide.
      - If you are still unable to locate the directory, you can instead use the `avrdude` instance installed with the Arduino IDE. Navigate to either `C:\Program Files (x86)\Arduino\hardware\tools\avr` (64-bit Windows) or `C:\Program Files\Arduino\hardware\tools\avr\` (32-bit Windows) ans skip to step 3.
2. In Windows Explorer, drill down into the `#.#.#arduino#` directory with the latest version number. For example, if both `6.0.1-arduino5` and `6.3.0-arduino9` are showing, navigate to the `6.3.0-arduino9` directory since 6.3.0 is the latest version number.
3. Copy the full path to the directory you are in. It will be something like `C:\Users\UserName\AppData\Local\Arduino15\packages\arduino\tools\avrdude\6.3.0-arduino9` where `UserName` is your user name and the last directory and the last directory is the one determined in the previous step. 
4. Open a [Plain Text](https://en.wikipedia.org/wiki/Text_editor) editor such as Notepad. Do not use a Word processor.
5. Enter an opening double quote `"` character then paste the path you just copied. Append `\bin\avrdude` to the end. Then enter a closing quote `"`. The end result will be something like this:
      ```
      "C:\Users\UserName\AppData\Local\Arduino15\packages\arduino\tools\avrdude\6.3.0-arduino9\bin\avrdude"
      ```
6. Enter a space followed by `-C"` making sure to use an uppercase C Then paste the same path fom step 3 again. Append `\etc\avrdude.conf` to the end of it and close the quotes. The end result wil be this so far:
      ```
      "C:\Users\UserName\AppData\Local\Arduino15\packages\arduino\tools\avrdude\6.3.0-arduino9\bin\avrdude" -C"C:\Users\UserName\AppData\Local\Arduino15\packages\arduino\tools\avrdude\6.3.0-arduino9\etc\avrdude.conf"
      ```
7. Enter a space followed by the value `-v -patmega32u4 -cavr109 -P`. Immediately after the `-P` (i.e. no space) enter in all uppercase the COM port determined in the [Prerequisite](#prerequisite-determine-bootloader-com-port) section above. For example, if yuo determined it to be `COM6` you will enter `COM6`. Then enter a space followed by `-b57600 -D`. So far you should have something like this:
      ```
      "C:\Users\UserName\AppData\Local\Arduino15\packages\arduino\tools\avrdude\6.3.0-arduino9\bin\avrdude" -C"C:\Users\UserName\AppData\Local\Arduino15\packages\arduino\tools\avrdude\6.3.0-arduino9\etc\avrdude.conf" -v -patmega32u4 -cavr109 -PCOM6 -b57600 -D 
      ```
8. Next enter a space followed by the value `-b57600 -D -U"` (including the opening double quote at the end.
9. Paste the value you determined in [Part 1: Create the Binary](#part-1-create-the-binary). and then enter (without any spaces) the value `:i"` (including the closing quote). You should now have the final full command:
      ```
      "C:\Users\UserName\AppData\Local\Arduino15\packages\arduino\tools\avrdude\6.3.0-arduino9\bin\avrdude" -C"C:\Users\UserName\AppData\Local\Arduino15\packages\arduino\tools\avrdude\6.3.0-arduino9\etc\avrdude.conf" -v -patmega32u4 -cavr109 -PCOM6 -b57600 -D -U"flash:w:C:\Users\UserName\Documents\Arduino\My-Model01-Firmware\My-Model01-Firmware.ino.model01.hex:i"
      ```
10. Double check your command carefully.
12. Use _File > Save As_  in Notepad to save this command somewhere.
13. You can now proceed to [Part 3: Execute the Command](#part-3-execute-the-command) below.



## Part 3: Execute the Command

Below are two options based on whether or not you have a second keyboard (other than the Model 01 ) attached to you PC. 

### Option 1 - You have a second keyboard (other than the Model 01) attached to the computer 

1. Open the command you created in [Part 2: Create the Command to Use](#part-2-create-the-command-to-use). Make sure there is no trailing spaces or return/newline characters after the command. To check this in Notepad, hit the cursor down arrow key `↓` on your keyboard. The cursor should _not_ move to the next line but stay on the first line with your command. If it does move down, delete the return/newline character at the end of your command. Test again to make sure no additional new lines need to be deleted. (Don't forget to save the changes.)
2. Open a command Window in one of the following ways:
    - Search for `cmd` in the start menu
    - Type `Win+R` to open the _Run_ dialog. Enter `cmd` and click OK
3. Copy the edited command from NotePad by using _Edit > Select All_ and then _Edit > Copy_.
4. Paste the command into the command window after the C:\Users\UserName> prompt (the actual prompt may vary. It doesn’t matter.) **Note that Ctrl+V will NOT work in the command window.** Instead, right click in the window and select "Paste" from the context menu.
      - If you did not copy any new lines, the cursor should be at the end of the command and the command should not run. If it does run, simply use the the cursor down arrow key `↑` on your keyboard to retrieve the command from history.
5. Make sure you have a fresh binary created by running __ in the Arduino IDE as discussed in [Part 1: Create the Binary](#part-1-create-the-binary).
6. Unplug your Model 01 from PC. Wait a good 10 seconds. You should hear the standard USB disconnect tone. If you want to be absolutely sure, make sure that the “Keyboardio Model 01” no longer shows under “Ports (CON & LPT)” in Device Manager. (See [Open the device Manager](Installing-USB-Driver-on-Windows.md#procedure-open-the-device-manger) for details.)
7. Make sure the command window has focus. Hold down the `prog` key on your keyboard and plug it into the PC. As soon as you see the red light under the `prog` key come on, hit Enter on your second keyboard (not the Model 01) so the command we pasted into the command window runs. (You can let go of the `prog` key)
8. The firmware should upload and end with the statement `avrdude done.  Thank you.`
9. To rerun the command, use the the cursor down arrow key `↑` on your keyboard to retrieve the command from history. Then return to step 5. Rinse and repeat as needed.


### Option 2 - You do NOT have a second keyboard (other than the Model 01) attached to the computer

1. Open the command you created in [Part 2: Create the Command to Use](#part-2-create-the-command-to-use). We want to have a single newline return character after the command. Here;s how to check this in Notepad:
   1. Make sure the command is on the very first line in Notepad
   2. Hit the cursor down arrow key `↓` on your keyboard. If it moves down, you hae a newline. If not, use the `End` key to go to the end of the line and hit `Enter`. Save your changes. 
   3. Be sure there is only a single newline. If you hit the cursor down arrow key `↓` a second time, it should not move to another new line.
2. Open a command Window in one of the following ways:
       - Search for `cmd` in the start menu
       - Type `Win+R` to open the _Run_ dialog. Enter `cmd` and click OK
3. Copy the edited command from NotePad by using _Edit > Select All_ and then _Edit > Copy_.
4. Make sure you have a fresh binary created by running __ in the Arduino IDE as discussed in [Part 1: Create the Binary](#part-1-create-the-binary).
5. Unplug your Model 01 from PC. Wait a good 10 seconds. You should hear the standard USB disconnect tone. If you want to be absolutely sure, make sure that the “Keyboardio Model 01” no longer shows under “Ports (CON & LPT)” in Device Manager. (See [Open the device Manager](Installing-USB-Driver-on-Windows.md#procedure-open-the-device-manger) for details.)
6. Hold down the `prog` key on your keyboard and plug it into the PC. As soon as you see the red light under the `prog` key come on, you can let go of the `prog` key, and use your mouse to right click in the command window and select "Paste". The command will paste into the window. And since it has a newline character on the end, it should run.
7. The firmware should upload and end with the statement `avrdude done.  Thank you.`
8. To rerun the command, simply go to step 3.
