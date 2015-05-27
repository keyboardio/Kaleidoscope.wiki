Right now, installation requires the Arduino IDE.

For production, we'll have an optional GUI configurator and cross-platform custom firmware uploader. It's one of the things we'll be doing rather than twiddling our thumbs while the production keyboards are manufactured. 


1) Install version 1.6 of the Arduino IDE from http://arduino.cc/download -- Unfortunately the version packaged in Ubuntu is too ancient to support Arduino's new way of doing 3rd-party hardware. I'm not aware of Ubuntu packages for 1.6. 

Assuming you're untarring in the download directory:

$ cd ~/Downloads
$ tar xvf ./arduino-1.6.3-linux64.tar.xz

To let Arduino talk to the device over the serial port, you'll need to be in the 'dialout' group.

From a shell:

$ groups 

If you see dialout in the list, you're good to go. If you don't, you'll have to add yourself and then get Linux to recognize the change in your current shell:

$ sudo adduser $USER dialout
$ su -  $USER


2) Download the Keyboardio firmware:

$ git clone https://github.com/obra/KeyboardioFirmware/
$ git co swap-alt-cmd 

3) Add the Keyboardio hardware definition to your Arduino IDE.

Assuming you've checked out the KeyboardioFirmware git repository into your home directory:

$ mkdir -p $HOME/Arduino/hardware 
$ ln -s ~/KeyboardioFirmware/hardware/keyboardio ~/Arduino/hardware/keyboardio

4) Launch the Arduino IDE

$ ~/Downloads/arduino-1.6.3/arduino

5) Open ~/KeyboardioFirmware/KeyboardioFirmware.ino  
6) From the 'Tools' menu, navigate to the 'Board' submenu and pick 'Keyboardio model01'

7) From the 'Tools' menu, navigate to the 'Port' submenu and pick 'ttyACM0' (or whatever the highest-numbered ttyACM port is.)

8) From the 'File' menu, select 'Upload'

With the beta bootloader, there's a chance you'll need to 'Upload' twice to make things go. 





