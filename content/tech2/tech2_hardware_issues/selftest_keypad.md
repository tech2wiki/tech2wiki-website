---
sort: 200
---
# Keypad self test

This test checks every key of the Tech2 separately. Do this if a key doesn't respond, or if the Tech2 does something else than you expect.

## Running the test

1.  Switch on the Tech2 and press `ENTER` on the title screen.
2.  `F4`: Tool Options (`F3` in some versions)
3.  `F3`: Self Test
4.  Read the instructions on the screen and press `EXIT`.
5.  `F3`: Selectable Main PCB
6.  `F3`: Keypad
7.  Press the key that is shown after `Press This Key`. The Tech2 starts with `F0`.
8.  Check the result and press the next key that the Tech2 asks for.

Go through all keys in the order on the screen: `F0` to `F9`, and then the other keys. Don't skip any, because the test fails if you stop too early.

| On the screen | Meaning |
| --- | --- |
| `Press This Key` | The key you have to press now |
| `Actual Key Pressed` | The key that the Tech2 detected |
| `Key Pressed Status` | `Pass` means that the key works |
| `Current Abort Key` | Press this key to stop the test. It changes during the test. |

## Results

| What happens | Possible cause |
| --- | --- |
| Nothing happens when you press a key | The key makes no contact |
| Another key is detected | Dirt or moisture, or a fault in the keypad |
| Several keys in a row or column fail | A fault in the connection of the keypad |

Clean the keypad with a soft cloth and a little mild cleaner. Don't spray anything on it. Let it dry and repeat the test.

Does one key keep failing? You can often work around it. There are two `ENTER` and two `EXIT` keys, and you can choose menu items with the arrow keys instead of the function keys.

Sources: [GM Tech2 user guide](/content/media_archive/pdf/gm_tech2_user_guide.pdf) and [photo instructions (PDF)](odb2_gm_tech2_keypad_test.pdf) by UOBD2
