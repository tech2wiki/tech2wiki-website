---
sort: 200
---
# Folders and files

After [cloning the repo](/content/contributing_to_tech2wiki/cloning_the_repo.html) you see many folders. For most changes you only need one: `content`. All pages and their images are in there.

## Where do you find a page?

The address of a page shows you where its file is:

| Address on the website | File in the repository |
| --- | --- |
| `/content/techline/` | `content/techline/README.md` |
| `/content/tech2/tech2_kit/tech2_pcmcia.html` | `content/tech2/tech2_kit/tech2_pcmcia.md` |
| The homepage | `README.md` in the main folder |

An address that ends in `/` belongs to a folder. Its text is in the `README.md` of that folder. For other pages, replace `.html` with `.md`.

## Folders you may need

| Folder | What is in it |
| --- | --- |
| `content` | The pages and their images. See [which subject belongs where](/content/contributing_to_tech2wiki/structure_of_articles.html#step-1-choose-a-folder). |
| `assets/binfiles` | Card images for the Tech2 and Tech2Win, as zip files |
| `assets/tools` | Programs for use with the Tech2 |

## Technical folders

You only need these to change how the website looks or works. A mistake here can affect every page, so [test it first](/content/contributing_to_tech2wiki/testing_changes_locally.html).

| Folder | What is in it |
| --- | --- |
| `assets/images` | Icons and the animated picture of the website |
| `assets/js` | The scripts for the menu and the search |
| `assets/css` and `_sass` | The colours, fonts and style |
| `_includes` and `_layouts` | The parts that every page has, such as the menu and the footer |

## Separate files

| File | What it is for |
| --- | --- |
| `_config.yml` | The settings of the website |
| `Gemfile` | The list of software needed to test the wiki |
| `CNAME` | The web address of the wiki. Don't change this. |

Do you see a folder called `_site`? It is made automatically when you test the wiki. Don't change anything in it, because it is overwritten each time.
