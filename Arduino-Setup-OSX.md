1) Install the Arduino IDE 1.6. You can download it at: http://arduino.cc/en/Main/Software

2) Download the Keyboardio firmware:

git clone https://github.com/obra/KeyboardioFirmware/

3) Add the Keyboardio hardware definition to your Arduino IDE. Assuming you've checked out the KeyboardioFirmware git repository into your home directory:

    $ cd ~/Documents/Arduino
    $ mkdir -p ~/Documents/Arduino/hardware
    $ ln -s ~/KeyboardioFirmware/hardware/keyboardio ~/Documents/Arduino/hardware/keyboardio