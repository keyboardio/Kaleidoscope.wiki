Right now, installation requires the Arduino IDE.

For production, we'll have an optional GUI configurator and cross-platform custom firmware uploader. It's one of the things we'll be doing rather than twiddling our thumbs while the production keyboards are manufactured. 

1) Install and configure the Arduino IDE with Keyboardio drivers:

Follow the instructions [in the Readme](https://github.com/keyboardio/KeyboardioFirmware/blob/master/README.md#getting-started).

2) Launch the Arduino IDE

3) With the Arduino IDE, open ~/KeyboardioFirmware/KeyboardioFirmware.ino  

4) From the 'Tools' menu, navigate to the 'Board' submenu and pick 'Keyboardio model01'

5) From the 'Tools' menu, navigate to the 'Port' submenu
 * On linux, pick 'ttyACM0' (or whatever the highest-numbered ttyACM port is.)
 * On OSX, pick "tty.usbserial1234" (or whatever the highest-numbered tty.usbserial port is.)

6) On your Keyboard, hold the 'Prog' button 

6) From the 'File' menu, select 'Upload'

With the beta bootloader, there's a chance you'll need to 'Upload' twice to make things go. 





