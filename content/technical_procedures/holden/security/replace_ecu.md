---
sort: 240
---
# Replacing ECU

The ECU (engine control unit) is linked to the security system of the car. If you install another one, you first have to release it with a security code and then link it again. This page describes how to do that with a used ECU.

Read [Before you start](/content/technical_procedures/#before-you-start) first. The original description doesn't say for which models it is. It mentions a PIM (Powertrain Interface Module), so your car must have one.

## Requirements

*   Tech2
*   A card with [Holden software](/content/tech2_pcmcia/available_tech2_.bin-files/tech2_holden.html)
*   The original ECU, which must still work
*   The replacement ECU
*   The four-digit security code of __both__ ECUs. You get these from Holden on the basis of the VINs. Expect to have to prove that you own the car.

The Holden brand no longer exists. Contact GM or a former Holden dealer before you buy an ECU, to be sure that you can still get the codes.

## Step 1: get the codes

1.  Write down the VIN of the car. This belongs to the original ECU.
2.  Install the replacement ECU temporarily.
3.  Open the module information with the Tech2 and write down the VIN in the replacement ECU.
4.  Ask Holden for the four-digit security code of each VIN.

Don't continue until you have both codes. Write down clearly which code belongs to which ECU.

| | VIN | Security code |
| --- | --- | --- |
| Original ECU | | |
| Replacement ECU | | |

## Step 2: reset both ECUs

1.  Install the original ECU.
2.  Select `ECU` on the Tech2, and then `Special Functions` > `Reset ECU`.
3.  Follow the instructions and enter the code of the __original__ ECU.
4.  Switch off the ignition and install the replacement ECU.
5.  Select `ECU` > `Special Functions` > `Reset ECU` again.
6.  Follow the instructions and enter the code of the __replacement__ ECU.

## Step 3: link the replacement ECU

Use the code of the __original__ ECU for both links, because it belongs to the VIN of the car.

1.  Go to `BCM` > `Special Functions` > `BCM to PIM link` and follow the instructions.
2.  Go to `ECU` > `Special Functions` and perform the PIM to ECU link.

## Step 4: finish

1.  Clear the trouble codes of the BCM, the PIM and the ECU.
2.  Switch the ignition off and on, and start the engine.
3.  Let the engine run and read the trouble codes again.
4.  Take a test drive.

## It doesn't work

| Problem | What to check |
| --- | --- |
| A code isn't accepted | Whether you use the code of the right ECU. Don't keep guessing, because the module can block further attempts for a while. |
| The engine starts and stops straight away | The links in step 3. Repeat them in the same order. |
| The engine runs badly | Whether the replacement ECU is for the same engine and transmission |
