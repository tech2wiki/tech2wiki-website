---
sort: 100
---
# Tech2 self test

This test checks the main circuit board and the VCI module, which handles the communication with the car. If everything passes, you don't need to do any other tests of the Tech2 itself.

## What you need

*   A memory card with software
*   A [power supply](/content/tech2/tech2_kit/tech2_power_supplies_and_cables.html)
*   The DLC loopback adapter (3000109)
*   The [RS-232 loopback plug](/content/tech2/tech2_using/connecting_to_techline/rs232_loopback_plug/) (3000112), if you also want to test the serial port

## Preparation

1.  Disconnect the CANdi module. The test isn't reliable with the module connected.
2.  Attach the DLC loopback adapter directly to the bottom of the Tech2, where the DLC cable normally goes.
3.  Insert the RS-232 loopback plug into the port closest to the keypad.
4.  Connect the power supply to the bottom of the Tech2.

## Running the test

1.  Switch on the Tech2 and press `ENTER` on the title screen.
2.  `F4`: Tool Options (`F3` in some versions)
3.  `F3`: Self Test
4.  Read the instructions on the screen and press `EXIT`.
5.  Choose a test:

| Test | What it checks |
| --- | --- |
| `F0`: Automated Main PCB and VCI | Everything. Choose this one if you aren't sure. |
| `F1`: Automated Main PCB | Only the main circuit board |
| `F2`: Automated VCI | Only the VCI module |
| `F3`: Selectable Main PCB | One part of the main circuit board |
| `F4`: Selectable VCI | One part of the VCI module |
| `F5`: Power On Self Test Results | The result of the test at start-up |
| `F6`: Hardware ID | Information about the hardware |

When the test is finished, you can view the details with the soft keys `Main Details` and `VCI Details`. Press `EXIT` when you are done. The Tech2 asks you to switch it off and on again.

## Results of the main circuit board

| Test | If it fails |
| --- | --- |
| RAM / ROM | Switch the Tech2 off and on and repeat the test |
| RS-485 loopback | You can ignore this, because the Tech2 doesn't use this port |
| RS-232 loopback | Check the loopback plug, see [RS232 self test](/content/tech2/tech2_hardware_issues/selftest_rs232.html) |
| Keypad | Press all keys. If you stop too early, the test fails as well. See [Keypad self test](/content/tech2/tech2_hardware_issues/selftest_keypad.html). |
| PCMCIA | Check that the card is inserted properly. Both slots are tested, so an empty slot shows `Card not present`. |
| Display controller | Look at the screen yourself and check that everything is shown correctly |
| Sound transducer | Listen whether you hear a sound |
| Real-time clock | Set the clock and test again. If the time is wrong again after switching off, the clock doesn't keep it. |

## Results of the VCI module

| Result | Meaning |
| --- | --- |
| Everything shows `Pass` | The VCI module works |
| `HBCC` or `CCD` fails or shows `IGNORED` | According to GM, this has no effect on GM cars. The `CCD` test does matter for some SAAB models. |
| `TPU12` and `TPU15` fail or are missing | The CANdi module won't work with this VCI module |
| Several tests fail | Check that the loopback adapter is attached properly, and test again |
| It keeps failing | The VCI module is probably faulty, see [VCI module malfunctioning](/content/tech2/tech2_hardware_issues/faulty_vci.html) |

## Testing the DLC cable

Attach the DLC cable to the Tech2, put the loopback adapter on the other end and run `F2`: Automated VCI again. If the test passes without the cable and fails with it, the cable is faulty.

Only `TPU13` and `TPU14` are missing in this test. That is normal, because the cable doesn't have these connections.

Sources: [GM Tech2 user guide](/content/media_archive/pdf/gm_tech2_user_guide.pdf) and [photo instructions (PDF)](odb2_gm_tech2_self_test.pdf) by UOBD2
