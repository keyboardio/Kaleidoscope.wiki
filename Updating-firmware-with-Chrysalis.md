Chrysalis is Keyboardio's graphical configuration tool for the Model 01 and other keyboards powered by Kaleidoscope.

As of October 2019, Chrysalis is still in beta. It currently lets you change your keyboard's key layout, LED color scheme, and update your keyboard's firmware without the need to install the Arduino IDE or compile anything. 

If flashing with Chrysalis doesn't work for you or you're interested in compiling your own firmware, you can use the Arduino IDE on a computer running macOS, Windows or Linux to build and install new firmware. You can find instructions for installing the Arduino IDE and using it to flash new firmware onto the Model 01 [[on this wiki page|Install Arduino]].

**This guide was last updated for Chrysalis version 0.6.2, though screenshots may be from earlier versions**


## 1. Download and install Chrysalis


Start by following the installation instructions [[over here|Installing-Chrysalis]].

## 2: Open Chrysalis' menu

![](images/chrysalis/flashing/02-open-hamburger.png)

## 3: Select "Firmware Update"

![](images/chrysalis/flashing/03-firmware-update.png)

## 4: Hold down the `Prog` key on your keyboard

![](images/chrysalis/flashing/04-press-prog.png)

## 5: Click the "Update" button

![](images/chrysalis/flashing/04-click-update.png)

Chrysalis will tell your keyboard to switch into programming mode. When this happens, the `Prog` key will turn red. Once you see the `Prog` key turn red, you can release it.

![](images/chrysalis/flashing/06-flashed-ok.png)

If everything goes as planned, you'll see the keys on the left side of your keyboard flash red, one by one. 
 Chrysalis will then display a green banner at the bottom of the window to tell you that everything went ok. It's now safe to quit Chrysalis and use your keyboard.


![](images/chrysalis/flashing/07-failure.png)

If something goes wrong, Chrysalis will show a red error banner at the bottom of the window. You can try unplugging your keyboard, plugging it back in and repeating the flashing process from step 4.

Alternatively, [[you can use the traditional Arduino-based flashing process|Install Arduino]].

If you need a hand, please drop us a line at help@keyboard.io.
