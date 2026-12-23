---
sort: 100
---
# Key Programming

With these steps you add a key to a Holden VR, VS or VT Commodore. Read [Before you start](/content/technical_procedures/#before-you-start) first.

## Requirements

*   Holden VR, VS or VT Commodore
*   Tech2
*   A card with [Holden software](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_holden.html)
*   A key that already works, and the new key
*   The security light on the dashboard must be off. If it is on, the alarm is still active. Unlock the car with a working key first.

## Good to know

*   A maximum of six keys can be programmed to the car.
*   A programmed key can't be deleted. Do you buy a used car? Then keys of previous owners may still work. Ask for all of them.
*   Because of the maximum, only program keys that you really want to use.

## Procedure

1.  Connect the Tech2 to the car and switch on the ignition with the key that works.
2.  Go to the `BCM`.
3.  Read the trouble codes, write them down and clear them.
4.  Select `Security`.
5.  Select `Program additional key`.
6.  Follow the instructions. When the Tech2 asks for it, take out the key and switch on the ignition with the new key.
7.  Wait until the Tech2 reports that the key has been programmed.
8.  Take out the key.

## Checking the result

1.  Lock and unlock the car with the new key.
2.  Start the engine with it.
3.  Test the old keys as well.

## It doesn't work

| Problem | What to check |
| --- | --- |
| The Tech2 refuses the new key | There may already be six keys. Then no more can be added. |
| The key fits but isn't recognised | Check that it is a key for this model, and that the contacts are clean |
| The security light stays on | Lock and unlock the car with a working key and try again |

See also [Replacing BCM/PCM](/content/technical_procedures/holden/security/bcm_pcm.html) if the BCM itself was replaced.
