---
sort: 200
---
# Connecting to a vehicle

You connect the Tech2 to a car with the DLC cable and an adapter that fits the diagnostic connector of the car. For most cars this is the 16-pin OBD-II connector. See [Which adapter do you need?](/content/tech2/tech2_kit/tech2_adapters_and_accessories.html#which-adapter-do-you-need) for the others.

## Connecting

1.  Switch off the ignition of the car and the Tech2.
2.  Attach the DLC cable to the bottom of the Tech2 and tighten the two screws by hand.
3.  Does your car need a CANdi module? Then put it between the DLC cable and the adapter. See [CANdi](#candi).
4.  Attach the adapter to the other end.
5.  Plug the adapter into the diagnostic connector of the car. In cars with OBD-II it is usually under the dashboard on the driver's side.
6.  Does the car have an older connector? Then connect an [external power source](/content/tech2/tech2_kit/tech2_power_supplies_and_cables.html) to the DLC cable. A car with OBD-II supplies the power itself.
7.  Switch on the ignition and press `PWR` on the Tech2.

Always use the power connector on the DLC cable when the Tech2 is connected to a car, and not the one at the bottom of the Tech2.

## While you are working

*   Only run the engine outside or with good ventilation. Exhaust gas is poisonous.
*   Connect a suitable battery charger or power supply to the car if the ignition is on for a long time.
*   Don't disconnect the cable and don't switch off the ignition while you change or program something in the car, unless the Tech2 asks you to.
*   Keep the cable away from the pedals and moving parts.

## CANdi

Some cars with a CAN bus also need a [CANdi module](/content/tech2/tech2_kit/tech2_adapters_and_accessories.html#candi-module).

[![CANdi module with close-ups of its two connectors](/content/media_archive/image_gallery/overview/tech2_overview_09_t.jpg)](/content/media_archive/image_gallery/overview/tech2_overview_09.jpg)

| Make | Model | Remarks |
| --- | --- | --- |
| SAAB | 9400 (900 94-98, 9-3 99-02 +03CV) | No CANdi support | 
| SAAB | 9440 (9-3 Sport 03-) | CANdi |
| SAAB | 9600 (9-5 98-05) | No CANdi support  |
| SAAB | 9600 (9-5 06-09) | CANdi |
| SAAB | 9650 (9-5 10-12) | Not compatible with Tech2 |

According to GM, the module doesn't affect cars that don't need it. Some other instructions warn that using it on the wrong car can damage the module or the Tech2. To be safe, only connect it if your car needs it.

Connect the module before you switch on the Tech2. If you connect it later, the Tech2 doesn't detect it, even if the light on the module flashes.

## Testing CANdi communication

1.  Connect the Tech2 to a car through the CANdi module, as described above. The module needs the ground connection of the car. With a 16-pin adapter and a power supply it fails the test, even if nothing is wrong.
2.  Switch on the Tech2 and look at the light on the module.
3.  Choose `Tool Options` > `CANdi Diagnostics`.
4.  Choose `POST Results` to see if the module started correctly, and which software version it has.
5.  Choose `Self Test` for a full test. The Tech2 shows the results at the end.

| Light on the module | Meaning |
| --- | --- |
| Flashes | The module works |
| On without flashing | Often a bad ground connection. Try another car. |
| Off | No power, or the module may be faulty |

There is also a [CANdi self test](/content/tech2/tech2_hardware_issues/selftest_candi.html) with photos.

### The Tech2 doesn't find the module

1.  Switch off the Tech2, check all connections and switch it on again.
2.  Check that the [memory card](/content/tech2/tech2_kit/tech2_pcmcia.html) is 32 MB. A 10 MB card doesn't work with the module.
3.  Remove the CANdi module and run the [Tech2 self test](/content/tech2/tech2_hardware_issues/selftest_tech_2.html), including the VCI test.
4.  Run `Selectable VCI` > `More Tests` > `VCI TPU` with the DLC loopback adapter directly on the Tech2. `TPU12 and 15` must show `Pass`. If not, the VCI module is probably faulty.
5.  Repeat this test with the DLC cable between the Tech2 and the loopback adapter. If `TPU12 and 15` now fails or is missing, the DLC cable is probably faulty.

## No communication with the car

If the Tech2 shows `No Communications with Vehicle`, check these points in this order:

1.  Is the ignition on?
2.  Did you choose the right model and year?
3.  Is the software on the card meant for your car?
4.  Are all connectors attached properly, and are the pins straight and clean?
5.  Does the car need a CANdi module?
6.  Does the Tech2 work on another car? Then the problem is in the first car, for example a fuse or its diagnostic connector.
7.  Does it fail on every car? Test the DLC cable and the VCI module. See [VCI module malfunctioning](/content/tech2/tech2_hardware_issues/faulty_vci.html).

Source: [GM Tech2 user guide](/content/media_archive/pdf/gm_tech2_user_guide.pdf)
