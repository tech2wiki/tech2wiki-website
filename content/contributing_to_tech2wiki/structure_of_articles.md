---
sort: 500
---
# Adding a new page

Each page is a text file that ends in `.md`. The menu and the lists on the website are made automatically from these files, so you don't have to change them yourself.

## Step 1: choose a folder

| Subject | Folder in `content` |
| --- | --- |
| The Tech2 itself, its parts, use and faults | `tech2` |
| Memory cards and .bin files | `tech2_pcmcia` |
| Tech2Win | `tech2win` |
| TIS2000, GlobalTIS and the computer | `techline` |
| Changing something on a car | `technical_procedures`, in the folder of the brand |
| Buying a Tech2 | `tech2_buyers-guide` |
| Manuals, photos and videos | `media_archive` |
| Working on this wiki | `contributing_to_tech2wiki` |

Are you not sure? [Ask on GitHub]({{ site.repo }}issues).

## Step 2: create the file

Give the file a short name that describes the subject. Use lowercase letters, numbers and underscores, and no spaces: `rear_fog_lights.md`.

Write about one subject per page. This makes it easier to find with the search.

## Step 3: fill in the top of the file

Every page starts like this:

```
---
sort: 300
---
# Rear fog lights

Here comes your text.
```

| Line | Meaning |
| --- | --- |
| `sort: 300` | The place in the menu. The lowest number is at the top. |
| `# Rear fog lights` | The title of the page. This is also the name in the menu. Use one `#` only once per page. |
| `## Requirements` | A heading within the page. You can use as many as you need. |

Look at the numbers of the other pages in the folder. We leave a space of 100 between them, so that you can put a page in between: between 200 and 300, choose 250.

Now write your page. See [How we write](/content/contributing_to_tech2wiki/technical_writing.html) for tips.

## Do you need a new folder?

Only make a folder if there are several pages about the same subject. A folder looks like this:

```
rear_lights/
    README.md
    rear_fog_lights.md
    rear_fog_lights_01.jpg
```

The `README.md` is the first page of the folder. Write a short introduction in it. Its title is the name of the folder in the menu. Every folder needs this file.

This line in the `README.md` shows a list of all pages in the folder:

```
{% raw %}{% include list.liquid all=true %}{% endraw %}
```

## Is the menu getting too long?

For a folder with many small pages, add `hide_children: true` to its `README.md`:

```
---
sort: 300
hide_children: true
---
```

The pages are then left out of the lists and the menu. Link to them in the text instead. The [Tech2 shortcuts](/content/tech2/tech2_using/tech2_shortcuts/) are an example.

## Do you want to move or rename a page?

Its address then changes, and links from other websites stop working. Only do this if it is really necessary, and also change the links in the wiki itself.
