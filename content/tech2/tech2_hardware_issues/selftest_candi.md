---
sort: 400
---
# CANdi self test

This test checks the [CANdi module](/content/tech2/tech2_kit/tech2_adapters_and_accessories.html#candi-module), which you need for some cars with a CAN bus.

First run the [Tech2 self test](/content/tech2/tech2_hardware_issues/selftest_tech_2.html) without the CANdi module. If the VCI module or the DLC cable is faulty, this test can't work either.

## Connecting

1.  Attach the DLC cable to the Tech2.
2.  Attach the CANdi module to the other end of the DLC cable.
3.  Attach the 16-pin adapter to the CANdi module, and plug it into a car.
4.  Switch on the ignition of the car, and then the Tech2.

The module must get its power and ground from the car. With a power supply and the 16-pin adapter it fails, even if nothing is wrong. According to GM, you can use the 12-pin adapter (3000099) with a power supply instead.

## Running the test

1.  Press `ENTER` on the title screen.
2.  `F4`: Tool Options (`F3` in some versions)
3.  `F7`: CANdi Diagnostics (`F9` in some versions)
4.  `F0`: POST Results shows how the module started.
5.  `F1`: Self Test runs a full test.

## Results

| On the screen | What it is |
| --- | --- |
| CANdi Present | Whether the Tech2 found the module |
| Boot, App. and Hardware Revision | Versions of the software and hardware in the module |
| CANdi RAM, Boot, Resident and Application | The memory and software of the module |
| UART Data Link | The connection with the Tech2 |
| Low, Med. and High Speed Data Link | The three connections with the car |

Everything must show `Pass`. The full test checks more than `POST Results`, so always run that one too.

## The test fails

1.  Look at the light on the module. If it is on without flashing, there may be a bad ground connection. Try another car.
2.  Check all connectors, and switch the Tech2 off and on. Always connect the module before you switch on the Tech2.
3.  Check that the memory card is 32 MB.
4.  Did the power fail during an update of the module? The Tech2 updates the module again the next time.

See [The Tech2 doesn't find the module](/content/tech2/tech2_using/connecting_to_vehicle.html#the-tech2-doesnt-find-the-module) for more steps.

Sources: [GM Tech2 user guide](/content/media_archive/pdf/gm_tech2_user_guide.pdf) and [photo instructions (PDF)](odb2_gm_tech2_candi_self_test.pdf) by UOBD2
