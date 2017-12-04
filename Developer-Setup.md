## Page Status
_Caveat: this page was created by a newb without a global understanding of the system. Please update it if you know better._

## Who this page is for
This page is for developers who want to go beyond using the Arduino GUI in order to do more complicated things. (If you are happy with the Arduino GUI, then you can ignore this page.)

## How to set up your development environment
The dev enviroment setup process does not yet have a super clear set of instructions. 

See instructions [in the Model01-Firmware readme](https://github.com/keyboardio/Model01-Firmware) and [the Kaleidoscope readme](https://github.com/keyboardio/Kaleidoscope)

### Mac OS X Developer setup
0. If you are using the Arduino GUI's boards manager, stop. (TODO: explain how.)
1. Follow the instructions in the [Kaleidoscope readme](https://github.com/keyboardio/Kaleidoscope). This will create a directory structure like this:
```
$HOME 
    |____ kaleidoscope (note lower-case k)
    |     \
    |      |--- Arduino-Boards
    |      |--- Kaleidoscope (upper-case k)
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
3. Clone the Model01-Firmware _somewhere_ (TODO where ??)
4. Clone the Model01=Sketch _somewhere_ (TODO where ??)
5. `cd Model01=Sketch`
6. `make flash`. When you get the `Press ENTER to continue` prompt, hold down the `Prog` key on your keyboard, then press enter. You should see orange leds light up along the left half of your keyboard. When that command completes, the board should have the new layout. 
