# Welcome to the OSC2MidiBridge wiki!

## Introduction
This program is a bridge between the Behringer XR18 digital mixer (which communicate using OSC protocol) and the Behringer BCR2000 Rotary Controller (which communicate using MIDI protocol).
I need to control the XR18 in live situation with a physical controller. Native OSC controller are yet too expensive, so I decided to use my old BCR2000.

The bridge itself is quite simple: for every CC received from BCR2000 (when I move a controller or press a button on the BCR) it sends an OSC message with the value converted to float (or integer if needed, it depends on the message). On the other side, for every OSC message received (when I move fader or press something on the X-Air mixer) it update via MIDI message the BCR2000. There are some whistles and bells related to some "modificator" buttons (ie: the "Bank Switch" button, or the "FX Select" buttons).

Everything is written around my personal needs, but I think that the code could be easily bended to everyone else liking.

## Bus & Channels
The XR18 has 6 "general purpose" mono bus, a stereo "Master LR" bus, a stereo "Aux" bus and 4 stereo "FX bus".
My workflow is to use "Master LR" to send the mix to the P.A. and 2 of the general purpose bus as "personal monitor" for my band (we are a duo, so only 2 monitor are needed). I use 8 channels (bass, guitar, voice, drums, keyboards, basspedals, click and sounds). The first 3 channels (bass, guitar, voice) are physical, analogic instruments which enter in XR18 through its analog input. The others channels (drums, keyboards, basspedals, click and sounds) are digitally generated from my computer thanks to "Ableton Live" and passed to XR18 via USB.

So I need to have control of 8 channels on 3 bus.

## BCR2000
The BCR2000 has essentially 4 rows of 8 rotary controllers, plus a lot of buttons and some "grouping" mechanism.
My BCR2000, in particular, ha a faulty controller: the first (from left) controller of the third (from top) row.
So, the third row is not completely usable for my immediate needs, I will use that on for other purposes.
So I mapped the BCR in this manner:
### Rotary Controllers:
1. first top row: controls the levels of Master LR bus
2. second row: controls Bus1 levels (phones A)
3. third row: controls some FX parameters (from second to eight controller)
4. fourth row: controls Bus2 levels (phones B)

### Buttons:
I assigned a button as "Bank Switch", so, if pressed, the channels controlled are 9-16 instead of 1-8. I will use this rarely, but it can be useful. With a second press the controllers are associate to Return level of Fx and Aux bus.
First row has natively a "group" mechanism: I use a button to select between "Levels", "Pan" and "Send to FX" for every channel (the fourth group is actually unassigned).
Under the first row of controllers there are 2 buttons for every channel: I assigned these to "Mute" and "Solo" functions
The 4 buttons next to the third row of controllers are the "Fx select": the third row controls (and reflect) the value of some parameters of the selected Fx: a "shift" mechanism permits to control 14 parameters for every Fx.
