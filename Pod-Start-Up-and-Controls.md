# Starting a Biome Pod

This is a guide to ensuring proper powering on and powering off of a Biome Pod along with an overview of the functions of the button controls on the back of the pod. Additional tips and troubleshooting for power and button control systems are included in this guide. 

## Powering On

1. Check if all necessary components are plugged into the lower power strip on the rear side of the pod and make sure the power strip is connected to appropriate power source

1. Turn the switch to the 'Reset' position to turn on power to all connected components. Wait ~5 sec for RockPi to boot before continuing to the next step. (It is not advised to turn off power using the switch at this point in the process as it may interfere with the boot up of the RockPi) 

## Control Panel

### Running the Code

1. While all components are powered, press the green button (second from bottom) to start the tracking Python script. Please note, this may take a couple seconds before the tentacle begins to move. 

1. Pressing the green button again will stop the Python script if it is still running

**Note: The script can be toggled on and off for as many times as needed while the RockPi is running**

### Manual Controls

1. todo~

### Powering Off

**Warning: Do NOT shut off power using the power strip switch while the RockPi is still running. Doing so could interfere with process that are currently running on the RockPi** 

1. If the script is running, press the green button (second from bottom) to toggle it off. 

1. Press the red shutdown button to begin shutdown of the RockPi. Wait ~5 seconds for RockPi to shutdown completely before moving on. (note: this does not turn off power to any of the devices that are connected to the power strip. It only ensures that the RockPi is shutdown correctly and can be safely powered off.)

1. The power can be now safely turned off using the power strips switch.

### Rebooting the RockPi

There is no way of rebooting the RockPi without turning off the power to the other components. If you wish to restart the RockPi, power off the Pod (see Powering Off) and power it back on again (see Powering On).
