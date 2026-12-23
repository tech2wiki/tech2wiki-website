---
sort: 100
---
# Security access

For some changes the Tech2 first needs permission from a computer. SAAB calls this security access. It protects functions that have to do with theft, such as adding a key.

## When do you need it?

You mainly need it for the 9-3 Sport (type 9440), for example to:

*   [add a key](/content/technical_procedures/saab/security/key_management.html)
*   add or remove accessories and control modules
*   change [the unlock logic](/content/technical_procedures/saab/security/unlock_logic.html) or [the lights](/content/technical_procedures/saab/lighting/drl.html)

The Tech2 shows a message if you need it. You don't have to know a code: the computer gives the permission to the Tech2 directly.

## What you need

*   The Tech2 with a SAAB card, and a [CANdi module](/content/tech2/tech2_using/connecting_to_vehicle.html#candi)
*   A computer with [TIS2000](/content/techline/installing_tis2000.html) or [GlobalTIS](/content/techline/installing_globaltis.html)
*   A [serial connection](/content/tech2/tech2_using/connecting_to_techline/) between the Tech2 and the computer
*   A [power supply](/content/tech2/tech2_kit/tech2_power_supplies_and_cables.html) for the Tech2, for when it isn't connected to the car

## Getting access

1.  __In the car__: start the change you want to make. The Tech2 asks for security access and stores the request, together with the data of the car.
2.  Switch off the Tech2 and disconnect it from the car. Don't remove the memory card, because the request is on it.
3.  __At the computer__: disconnect the CANdi module. Connect the power supply and the serial cable, and switch on the Tech2. Wait for the title screen.
4.  Start TIS2000 or GlobalTIS and choose `Security Access`. In TIS2000 this can also be called `Get Security Access`.
5.  Choose the Tech2 if the program asks for the device, and follow the instructions. The program reports when the access has been granted.
6.  __Back in the car__: connect the Tech2 with the CANdi module again and repeat the change. The Tech2 now continues.

The names on the screen can differ for each version of the software.

The access is temporary. Therefore prepare everything first, and only get the access when you are ready to make the change. If the Tech2 asks for it again, repeat the steps.

## It doesn't work

| Problem | What to check |
| --- | --- |
| The computer doesn't find the Tech2 | [Connecting to Techline](/content/tech2/tech2_using/connecting_to_techline/#it-doesnt-work) |
| The program finds no request | Did the Tech2 ask for access in the car? Is the same memory card still in it? |
| The Tech2 can't store the request | Is the write protection of the card switched off? |
| The access isn't accepted in the car | Are you working on the same car? Has too much time passed? Then start again. |

Is this too much trouble for one change? A SAAB specialist can usually do it quickly.

Source: discussions on [SaabCentral](https://www.saabcentral.com/threads/how-to-find-the-security-code.758390/)
