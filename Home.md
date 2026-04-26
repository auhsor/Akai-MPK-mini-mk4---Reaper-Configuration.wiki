# Set up:
Install all the drivers. 
Once installed the input device list will look like this:

<img width="180" height="140" alt="image" src="https://github.com/user-attachments/assets/96aaeecc-3d62-41f0-8530-7e8e90625276" />

The Output devices will look like this:

<img width="196" height="185" alt="image" src="https://github.com/user-attachments/assets/e87fcc9d-b1be-4773-81ca-2ad233e32188" />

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
