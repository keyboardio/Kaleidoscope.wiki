<h4>LED-ActiveModColor</h4>

A very simple plugin, that lights up the LED in white under any active modifier, for the duration of its activity. Also supports one-shots.


<h4>LED-Stalker</h4>

Demoed in the backer update, this adds an effect that stalks your keys: whenever a key is pressed, the LED under it lights up, and the slowly fades away once the key is released. This provides a kind of trailing effect.

There are two color schemes currently: Haunt, which is a white-ish, ghostly color that follows your fingers, and BlazingTrail, demoed in the video, which lights your keyboard on fire. It looks much better in real life.

<h4>GhostInTheFirmware</h4>

While preparing the video for the backer update, I came to the conclusion that trying to hold the camera in one hand, and then typing with the other is not only hard and uncomfortable, it is also pointless. Not only does my hand obstruct the video by hiding keys, there are much better ways to demo an effect: automate it!

This is what GhostInTheFirmware does: it plays a pre-recorded sequence, by emulating key presses, just as if the user physically pressed them. Frees up a hand, is repeatable, and looks better too!

<h4>Kaleidoscope-KeyLogger</h4>

The KeyLogger plugin, as the name suggests, implements a key logger for the Kaleidoscope firmware. It logs the row and column of every key press and release, along with the event, and the layer number, in a format that is reasonably easy to parse, to the Serial interface.

**A word of warning**: Having a key logger is as dangerous as it sounds. Anyone who can read the serial events from the keyboard, will know exactly what keys you press, and when. Unless you know what you are doing, and can secure your keyboard, do not enable this plugin.

<h4>Kaleidoscope-DualUse</h4>

There are a number of keys on our keyboards that we usually hold in combination with others. We also have keys that we usually press and release, and don't want to hold them for repeating. Then we have the others which we sometimes hold to repeat them, such as Space held to insert a number of whitespace characters. The interesting thing that falls out of this, is that there are keys we hold, but never tap, and others which we never hold. What if we could combine these?

What if we had a key that acted as Control when held, but Esc when tapped in isolation? No useful functionality lost, and we have one key less to place on the keyboard! We can even put Esc to a more convenient position, perhaps.

Dual-use keys do just this: if you hold them, and press any other key, they will act as a modifier or momentary layer switcher. If you hold them for a longer period, they - again - will act as modifiers / momentary switchers. But if you tap and release them in isolation, they will act as another key instead.

<h4>Kaleidoscope-EEPROM-Keymap</h4>

While keyboards usually ship with a keymap programmed in, to be able to change that keymap, without flashing new firmware, we need a way to place the keymap into a place we can update at run-time, and which persists across reboots. Fortunately, we have a bit of EEPROM on the keyboard, and can use it to store either the full keymap (and saving space in the firmware then), or store an overlay there. In the latter case, whenever there is a non-transparent key on the overlay, we will use that instead of the keyboard default.

In short, this plugin allows us to change our keymaps, without having to compile and flash new firmware. It does so through the use of the Focus plugin.

<h4>Kaleidoscope-Escape-OneShot</h4>

Turn the Esc key into a special key, that can cancel any active OneShot effect - or act as the normal Esc key if none are active. For those times when one accidentally presses a one-shot key, or change their minds.

<h4>Kaleidoscope-Leader</h4>

Leader keys are a kind of key where when they are tapped, all following keys are swallowed, until the plugin finds a matching sequence in the dictionary, it times out, or fails to find any possibilities. When a sequence is found, the corresponding action is executed, but the processing still continues. If any key is pressed that is not the continuation of the existing sequence, processing aborts, and the key is handled normally.

This behaviour is best described with an example. Suppose we want a behaviour where ``LEAD u`` starts unicode input mode, and ``LEAD u h e a r t`` should result in a heart symbol being input, and we want ``LEAD u 0 0 e 9 SPC`` to input é, and any other hex code that follows ``LEAD u``, should be handled as-is, and passed to the host. Obviously, we can't have all of this in a dictionary.

So we put ``LEAD u`` and ``LEAD u h e a r t`` in the dictionary only. The first will start unicode input mode, the second will type in the magic sequence that results in the symbol, and then aborts the leader sequence processing. With this setup, if we type ``LEAD u 0``, then ``LEAD u`` will be handled first, and start unicode input mode. Then, at the 0, the plugin notices it is not part of any sequence, so aborts leader processing, and passes the key on as-is, and it ends up being sent to the host. Thus, we covered all the cases of our scenario!

<h4>Kaleidoscope-LEDEffect-Breathe</h4>

Provides a breathing effect for the keyboard. Breathe in, breathe out.

<h4>Kaleidoscope-LEDEffect-Chase</h4>

A simple LED effect where one color chases another across the keyboard and back, over and over again. Playful colors they are.

<h4>Kaleidoscope-LEDEffect-Rainbow</h4>

Two colorful rainbow effects are implemented by this plugin: one where the rainbow waves through the keys, and another where the LEDs breathe though the colors of a rainbow. The difference is that in the first case, we have all the rainbow colors on display, and it waves through the keyboard. In the second case, we have only one color at a time, for the whole board, and the color cycles through the rainbow's palette.

<h4>Kaleidoscope-LEDEffects</h4>

The LEDEffects plugin provides a selection of LED effects, each of them fairly simple, simple enough to not need a plugin of their own. There are a number of different effects included in the package, all of them are available once including the header, and one's free to choose any number of them. See this page for diagrams of the layouts:

https://github.com/keyboardio/Kaleidoscope-LEDEffects

<h4>Kaleidoscope-LEDEffect-SolidColor</h4>

This plugin provides tools to build LED effects that set the entire keyboard to a single color. For show, and for backlighting purposes.

<h4>Kaleidoscope-ShapeShifter</h4>

ShapeShifter is a plugin that makes it considerably easier to change what symbol is input when a key is pressed together with ``Shift``. If one wants to rearrange the symbols on the number row for example, without modifying the layout on the operating system side, this plugin is where one can turn to.

What it does, is very simple: if any key in its dictionary is found pressed while ``Shift`` is held, it will press another key instead of the one triggering the event. For example, if it sees ``Shift + 1`` pressed together, which normally results in a ``!``, it will press ``4`` instead of ``1``, inputting ``$``.

<h4>LED-Stalker</h4>



<h4>LED-Stalker</h4>



<h4>LED-Stalker</h4>



<h4>LED-Stalker</h4>