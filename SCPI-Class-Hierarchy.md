This project uses SCPI commands to interface with lab equipment. SCPI commands are specifically encoded strings which are parsed by the instrument which determines which actions to perform. The following class hierarchy is used to handle SCPI commands:<br>

<img src = "https://github.com/HRG-Lab/Vector_Modulator_Control/blob/master/wiki_pics/SCPI%20Class%20Hierarchy.png" width = "470" height = "360"><br>

SCPI.py is a low level interface which provides functions to: 
* Initialize the socket connection with the instrument
* Reset the instrument to a clean state 
* encode and send commands to the instrument
* receive and decode data from the instrument
* Identify the model number and serial of the instrument
* Close the socket connection when the program is complete

This abstraction allows