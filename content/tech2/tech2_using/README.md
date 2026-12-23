---
sort: 200
---

# Using the Tech2

This page explains the basics: connecting the Tech2, finding your way through the menus, and viewing and saving data from the car. The other pages in this section go into more detail.

{% include list.liquid all=true %}

## First use

1.  Check that there is a [memory card](/content/tech2/tech2_kit/tech2_pcmcia.html) with software for your car in the Tech2.
2.  Connect the Tech2 to the car. See [Connecting to a vehicle](/content/tech2/tech2_using/connecting_to_vehicle.html).
3.  Switch on the ignition of the car, and press `PWR` on the Tech2. One beep means that the self test went well.
4.  The title screen shows the size of the card and the software version. Press `ENTER`.
5.  Choose `Diagnostics` in the main menu.
6.  Choose the model year and type of your car, and then the system, for example `Powertrain`, `Body` or `Chassis`.

Choose the car carefully. With the wrong model or year, the Tech2 may not find a system or may show the wrong data.

You can choose a menu item in two ways: move to it with the arrow keys and press `ENTER`, or press the function key in front of it, for example `F0`. Press `EXIT` to go back. See [Keypad](/content/tech2/tech2_kit/tech2_components.html#keypad) for all keys.

## Main menu

| Menu item | What it is for |
| --- | --- |
| Diagnostics | Read trouble codes and live data, and test or set parts of the car |
| Service Programming System | Program control modules, together with a computer |
| View Captured Data | View data that you saved earlier |
| Tool Options | Settings and self tests of the Tech2 |
| Getting Started | Explanation of the Tech2 on the screen |

The order and the function keys differ for each software version and brand. The names on this page are from the GM manual.

## Tool Options

| Option | What it does |
| --- | --- |
| Set Clock | Sets the date and time. Save them with the `Set Clock` soft key. |
| Set Screen Contrast | Sets the default contrast. A change with the `SHIFT` key only lasts until you switch off the Tech2. |
| Set Units | Switches between metric and English units |
| Self Test | Tests the Tech2, see [Tech2 self test](/content/tech2/tech2_hardware_issues/selftest_tech_2.html) |
| Programming Tech2 | Shows how to load software from a computer |
| Set Communication By-Pass Mode | Lets you look through the data screens without a car. Goes off again when you switch off the Tech2. |
| Make Duplicate PCMCIA Card | Copies a memory card |
| Set Language | Sets the language, if the card has more than one |
| CANdi Diagnostics | Tests the [CANdi module](/content/tech2/tech2_using/connecting_to_vehicle.html#testing-candi-communication) |

The screen gets a little lighter when the Tech2 is warm and darker when it is cold. That is normal.

## View data as a graph

The Tech2 can show up to three values in a graph while you are measuring. This makes short spikes and drops easy to see. The function is called Live Plot.

1.  Choose `Diagnostics`, your car and a system, and open the data display.
2.  Press the `More` soft key twice and choose `Live Plot`.
3.  Select up to three values and press `Accept`.

With `Pause` and `Resume` you stop and continue the graph. Under `More` you can zoom in and change the lowest and highest value.

## Save data with a snapshot

A snapshot records data for a while, so that you can look at it later. This helps with a fault that only happens now and then.

1.  Choose `Diagnostics` and your car, and then `Snapshot`.
2.  Choose the system and the data list you want to record.
3.  Choose what starts the snapshot (the trigger):
    *   __Manual Trigger__: you press a soft key.
    *   __Any Code__: any trouble code is stored.
    *   __Single Code__: one specific trouble code is stored.
4.  Choose where the trigger is in the recording: at the beginning, in the centre or at the end. The centre is a good choice, because you then see what happened before and after the fault.
5.  Press `Record Snapshot`. The Tech2 waits and shows `standby`.
6.  Press `Trigger` when the fault happens, if you chose the manual trigger.
7.  Wait a moment to record enough data, and press `EXIT` to save it.

Let a passenger operate the Tech2 if you do this while driving.

The snapshot is stored on the memory card, so the write protection of the card must be off. The card has room for at least two snapshots. You can view them under `View Captured Data`, or load them onto a computer with the Techline software.

Source: [GM Tech2 user guide](/content/media_archive/pdf/gm_tech2_user_guide.pdf)
