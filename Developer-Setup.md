## Page Status
_Caveat: this page was created by a newb without a global understanding of the system. Please update it if you know better._

## Who this page is for
This page is for developers who want to go beyond using the Arduino GUI in order to do more complicated things. (If you are happy with the Arduino GUI, then you can ignore this page.)

### Mac OS X Developer Setup
This setup has been verified from a blank slate on Mac OS X High Sierra.
1. If you are using the Arduino GUI's boards manager, stop. (TODO: explain how.)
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
2. You will also have a link from  `HOME/kaleidoscope/Arduino-Boards` to `$HOME/Documents/Arduino/hardware/keyboardio/avr` (TODO explain why)
3. `cd Model01-Firmware`
4. `make flash`. When you get the `Press ENTER to continue` prompt, hold down the `Prog` key on your keyboard, then press enter. You should see orange leds light up along the left half of your keyboard. When that command completes, the board should have the new layout. 
5. (TODO: is this actually necessary?) Clone the Model01-Sketch into `$HOME/kaleidoscope` 
