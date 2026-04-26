I don't know how this page work. I hope others can edit to fix my mistakes.

# Set up:
Install all the drivers. 
Once installed the input device list will look like this:

<img width="465" height="132" alt="image" src="https://github.com/user-attachments/assets/66dc3813-7b9b-4cc2-88cc-0cc0c8e3883a" />

The Output devices will look like this:

<img width="469" height="189" alt="image" src="https://github.com/user-attachments/assets/d5bfdc5c-658d-49bc-a356-985535c5cc32" />

If there are others related to the MPK, you will need to delete them as they are there from before the correct drivers were installed.

# The different Devices
* DAW Device
  I think this is for the transport controls
* MIDI Device
  I think this is for the piano key

# Mapping transport controls
1. Open up Actions in Reaper
2. Find the button to map. Eg Play/Stop
3. Click Add Action (bottom left)
4. Press Button

# Mapping Knobs
I think these will only map properly to Actions with a MIDI CC description. I think this is for continuous control.

1. Open up Actions in Reaper
2. Find the button to map. Eg _Track: Set volume for selected tracks (MIDI CC/OSC only)_
3. Click Add Action (bottom left)
4. Turn knob
5. You will want to set the option to Relative 1 (I don't know why but it works the best)

# Using the Knobs in Studio Instruments
For this you will need to switch from DAW mode to Plugin mode.

* Just press the PLUGIN/DAW button on the MPK.
*NOTE* this will also simultaneously control think ins the DAW - not what we want
