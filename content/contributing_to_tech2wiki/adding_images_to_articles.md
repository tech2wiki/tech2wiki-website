---
sort: 600
---
# Adding images

A good photo or screenshot often explains more than text. You add one in four steps.

## Step 1: check the image

*   Did you make it yourself, or are you allowed to share it? See [Copyright and license](/content/contributing_to_tech2wiki/copyright.html).
*   Is there personal data in it, such as a VIN, number plate or name? Cut it out or cover it.
*   Can you clearly see what it is about? Cut off the parts that don't matter.

Photos from a phone can contain the place where you took them. Remove the location before you share them.

## Step 2: make it the right size

| Kind of image | File type | Width |
| --- | --- | --- |
| Photo | `.jpg` | About 1000 pixels |
| Screenshot or drawing | `.png` | The original size, up to about 1000 pixels |

Large photos make a page slow. Are small details important? Then add two versions: a small one for the page, and a large one that opens when you click on it.

## Step 3: save it in the right place

*   Put the image in the same folder as the page.
*   Use lowercase letters, numbers and underscores, and no spaces: `tech2_self_test_01.jpg`.
*   Add `_thumb` to the name of a small version: `tech2_self_test_01_thumb.jpg`.

## Step 4: put it on the page

One image:

```
![Tech2 showing its title screen](tech2_title_screen.jpg)
```

A small image that opens the large one:

```
[![Tech2 showing its title screen](tech2_title_screen_thumb.jpg)](tech2_title_screen.jpg)
```

The text between the square brackets is a description. It is read aloud to people who can't see the image, and it is shown if the image can't be loaded.

| Not like this | But like this |
| --- | --- |
| `image1` | `Tech2 with the memory card slot open` |
| `error` | `Tech2 screen reading: No Communications with Vehicle` |

## Several images on one page

*   Put the explanation __above__ the image it belongs to.
*   Put a line between two images by typing `---`, with an empty line above and below it.

See [Genuine vs. clone](/content/tech2_buyers-guide/genuine-vs-clone/) for an example.

## The image isn't shown

*   Is the name exactly the same, including capital letters? `Photo.JPG` and `photo.jpg` are two different files.
*   Is the image in the same folder as the page?
*   Did you also add the image to your [commit](/content/contributing_to_tech2wiki/branching_strategy.html#step-3-save-your-change)?
