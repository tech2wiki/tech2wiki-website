---
sort: 200
---
# Replacing BCM/PCM

The BCM (Body Control Module) and the PCM (Powertrain Control Module) of a VT or VX Commodore know each other. If you replace one of them, you have to link them again. Otherwise the engine doesn't start.

Read [Before you start](/content/technical_procedures/#before-you-start) first.

## Requirements

*   Holden VT or VX Commodore
*   Tech2
*   A card with [Holden software](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_holden.html)
*   The new module
*   The six-digit security number of the new BCM. It is on top of the module or on the box. __Write it down before you install the module__, because you can't read it easily afterwards.
*   New remote keys. You have to use new ones for this procedure.

## Overview

1.  Install the module.
2.  Program a key to the new BCM.
3.  Link the BCM to the PCM.
4.  Program the other keys.

## Procedure

### Step 1: install the module

1.  Read all trouble codes first and write them down.
2.  Switch off the ignition and disconnect the battery.
3.  Replace the module and connect the battery again.

### Step 2: program a key

1.  Connect the Tech2 and select `VT/VX Commodore`.
2.  Go to `Body` > `BCM` > `Security` > `Program new key`.
3.  Press `ENTER` and follow the instructions.
4.  Enter the six-digit security number of the new BCM.
5.  Follow the instructions until the Tech2 is finished. The BCM stays disarmed.

### Step 3: link the BCM and PCM

1.  Go to the item for programming the BCM to PCM link.
2.  Press `ENTER` and wait until the programming is complete.

### Step 4: program the other keys

1.  Lock and unlock the car with the remote, and switch on the ignition. The BCM must disarm.
2.  Go back to `Security` and select the item for an additional key.
3.  Follow the instructions for each key. A VT Commodore can have a maximum of six keys.

## Checking the result

1.  Start the engine with each key.
2.  Test the central locking, the lights and the wipers.
3.  Clear the trouble codes, drive a short distance and read them again.

## It doesn't work

| Problem | What to check |
| --- | --- |
| The engine doesn't start or stops straight away | The link in step 3. Repeat it. |
| The security number isn't accepted | Check that it is the number of the new BCM, and not of the old one |
| A remote doesn't work | Whether it is a new one, and its battery |

If you only want to add a key, see [Key Programming](/content/technical_procedures/holden/security/keys.html).
