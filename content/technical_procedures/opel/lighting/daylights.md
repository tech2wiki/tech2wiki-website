---
sort: 100
---
# Daylights

This lets the lights of an Opel or Vauxhall switch on automatically when the engine is running. You change the variant of two control modules: one for the front and one for the rear.

## Requirements

*   Vectra C, Signum, Astra H or Zafira B
*   Tech2 with a [CANdi module](/content/tech2/tech2_using/connecting_to_vehicle.html#candi)
*   A card with [Opel / Vauxhall software](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_opel_vauxhall.html)
*   The security code from the Car Pass, for the Astra H and Zafira B

## Front lights

1.  Select `F0`: Diagnostics.
2.  Select the year and the model: `VECTRA C/Signum`, `Astra H` or `Zafira B`.
3.  Select `Body`.
4.  Choose `UEC`.
5.  Turn the ignition on and confirm the message about trouble codes.
6.  Select `F4`: Programming Functions.
7.  Select `Program Variant Coding`.
8.  Astra H and Zafira B: enter the code from the Car Pass and press `ENTER`.
9.  Look for `Daylight Variants`. Write down the current value and set it to `variant 1`.
10. Choose `program`.

The front lights now switch on when the engine is running.

## Rear lights

Repeat the same steps, but choose `REC` instead of `UEC` in step 4.

Also do this if you want to be visible from behind. With only the front lights on, it is easy to forget that the rear lights are off.

## Undoing the change

Follow the same steps and set the value back to what you wrote down.
