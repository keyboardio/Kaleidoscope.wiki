## Page Status
_Caveat: this page was created by a newb without a global understanding of the system. Please update it if you know better._

## Who this page is for
This page is for developers who want to go beyond using the Arduino GUI in order to do more complicated things. (If you are happy with the Arduino GUI, then you can ignore this page.)

### Mac OS X Developer Setup
This setup has been verified from a blank slate on Mac OS X High Sierra.
1. If you are using the Arduino GUI's boards manager, stop. The procedure _might_ be to go into the boards manager and click “uninstall” on the keyboardio hardware definitions. _If you do this step, please update this page to validate or correct this instruction._
2. Follow the instructions in the [Kaleidoscope readme](https://github.com/keyboardio/Kaleidoscope). 
3. Follow instructions in [in the Model01-Firmware readme](https://github.com/keyboardio/Model01-Firmware). (I cloned this repo inside `$HOME/kaleidoscope` which seemed to work.)
At this point, you should have a directory structure like this:
```
$HOME 
    |____ kaleidoscope (note lower-case k)
    |     \
    |      |--- Arduino-Boards
    |      |--- Kaleidoscope (upper-case k) 
    |      |--- Model01-Firmware
    |
    |----Documents
        \
         |--- Arduino
             \
               --- hardware
                   \
                     --- keyboardio
```
2. You will also have a link from `$HOME/kaleidoscope/Arduino-Boards` to `$HOME/Documents/Arduino/hardware/keyboardio/avr` (Why? See below.)
3. `cd Model01-Firmware`
4. `make flash`. When you get the `Press ENTER to continue` prompt, hold down the `Prog` key on your keyboard, then press enter, and release the prog key. You should see orange leds light up along the left half of your keyboard. When that command completes, the board should have the new layout. 

At this point, you've got a command-line workflow to install the default sketch. The next step is...

## How to use github to share your sketch
If you only want to develop locally, and don't want to share your setup or have public backups on github, you're done! You can make all the changes you want in the directories you cloned above.  
To modify the firmware and keep your own copy of it on github, fork the`Model01-Firmware` repo on github and check that out locally:
```
$ cd $HOME/kaleidoscope
$ git clone git@github.com:mygithubuname/Model01-Firmware.git mygithubuname-firmware
$ cd mygithubuname-firmware
$ make flash
edit edit edit edit
$ make flash
```

Modify your local copy to your heart's content, and push your changes to github whenever you want.

### Some explanations
Q: Why link from `$HOME/..../Arduino-Boards` into `$HOME/Documents/Arduino/hardware/keyboardio/avr`?

A: Most people like to keep their git checkouts in one top-level directory like `~/src`, but Arduino has two specific places it will look for hardware definitions:
1. One is their boards manager directory. 
2. The other is inside the _sketchbook_ directory. On OSX, that’s `Documents/Arduino/`. On linux, that’s just `Arduino/`.
This link lets us keep the git checkout in a top-level dir we control -- in this case, `$HOME/kaleidoscope` -- rather than buried in a directory owned by Arduino.