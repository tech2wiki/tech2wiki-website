---
sort: 100
---
# Cloning the repo

Cloning means: downloading a copy of the whole wiki to your own computer. You can then change pages, look at the result and send in your changes.

This is always the first step, also for a small correction. You only have to do it once.

## Before you start

*   Create a free account on [GitHub](https://github.com) if you don't have one yet.
*   Ask for write access in an [issue on GitHub]({{ site.repo }}issues), and mention your username. Anyone can download the wiki, but you need write access to send in a change.
*   Make sure that you have about 2 GB of free disk space. The wiki contains all the .bin files, so the download can take a while.

Then choose one of the two ways:

*   [GitHub Desktop](#with-github-desktop): a program with buttons, for Windows, macOS and Linux. Choose this one if you have never used Git.
*   [The command line](#with-the-command-line): for Windows, macOS and Linux. Choose this one if you already know Git.

## With GitHub Desktop

1.  Install GitHub Desktop:

    | System | Where do you get it? |
    | --- | --- |
    | Windows and macOS | [desktop.github.com](https://desktop.github.com) |
    | Linux | [GitHub Desktop for Linux](https://github.com/shiftkey/desktop#installation-via-package-manager). This version is made by volunteers, not by GitHub itself. |

2.  Start the program and sign in with your GitHub account.
3.  Open the [Tech2wiki repository]({{ site.repo }}) in your browser.
4.  Click the green `Code` button and then `Open with GitHub Desktop`.
5.  Choose a folder on your computer and click `Clone`.
6.  Wait until the download is finished.

Does step 4 do nothing? Then choose `File` > `Clone repository` in GitHub Desktop, and enter the address `{{ site.repo }}` under `URL`.

## With the command line

1.  Install Git if you don't have it yet:

    | System | How |
    | --- | --- |
    | Windows | Download and install [Git for Windows](https://git-scm.com/downloads/win). Keep the default options. |
    | macOS | Enter `xcode-select --install` in the Terminal, or `brew install git` if you use Homebrew |
    | Linux (Ubuntu and Debian) | Enter `sudo apt-get install git` in a terminal |

2.  Open a terminal. On Windows, open `Git Bash` from the Start menu. On macOS, open `Terminal`.
3.  Go to the folder where you want to put the wiki, for example:

    ```sh
    cd Documents
    ```

4.  Download the wiki:

    ```sh
    git clone https://github.com/tech2wiki/tech2wiki-website.git
    ```

5.  Go to the new folder:

    ```sh
    cd tech2wiki-website
    ```

## Did it work?

You now have a folder called `tech2wiki-website`. The pages of the wiki are in the folder `content`. They end in `.md`, and you can open them with any text editor. See [Folders and files](/content/contributing_to_tech2wiki/structure_of_repository.html) for the rest.

## What next?

1.  [Make a branch](/content/contributing_to_tech2wiki/branching_strategy.html) for your change.
2.  Change the pages. Read [how we write](/content/contributing_to_tech2wiki/technical_writing.html) first.
3.  [Look at the result](/content/contributing_to_tech2wiki/testing_changes_locally.html) on your own computer.
4.  Send in your change with a [pull request](/content/contributing_to_tech2wiki/branching_strategy.html#step-4-send-in-your-change).

Are you stuck? [Ask your question on GitHub]({{ site.repo }}issues).

## Words explained

| Word | Meaning |
| --- | --- |
| Repository, or repo | The folder with all the files of the wiki, including their history |
| Clone | A copy of the repository on your own computer |
| Branch | A separate version in which you make your change, without touching the rest |
| Pull request | A request to add your change to the wiki |
| Issue | A message on GitHub with a question, mistake or suggestion |
| Write access | Permission to send in changes |
| Terminal | A window in which you type commands |
