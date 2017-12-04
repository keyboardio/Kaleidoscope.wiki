# Page Status
This page is a placeholder for instructions for developer setup. 

# Who this page is for
This page is for developers who want to go beyond using the Arduino GUI in order to do more complicated things.

# How to set up your development environment
The dev enviroment setup process does not yet have a super clear set of instructions. 
See instructions [in the Model01-Firmware readme](https://github.com/keyboardio/Model01-Firmware) and [the Kaleidoscope readme](https://github.com/keyboardio/Kaleidoscope)

# Mac OS X Developer setup
_Caveat: this section was written by a newb without a global understanding of the system. Please update it if you know better. _
1. Follow the instructions in the [Kaleidoscope readme][https://github.com/keyboardio/Kaleidoscope]. This will create a directory structure like this:
```
$HOME 
    |____ Kaleidoscope
    |     \
    |      |--- Arduino-Boards
    |      |--- Kaleidoscope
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
3. Clone the Model01-Firmware _somewhere_ (?? where ??)
4. Clone the Model01=Sketch _somewhere_ (?? where ??)
5. `cd Model01=Sketch`
6. `make flash`. When you get the `Press ENTER to continue` prompt, hold down the `Prog` key on your keyboard, then press enter. 
