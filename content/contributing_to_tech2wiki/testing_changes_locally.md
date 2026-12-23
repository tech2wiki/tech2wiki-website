---
sort: 700
---
# Testing your changes

You can run the wiki on your own computer and see your changes before you send them in. Nobody else can see this version.

## What do you need?

*   A [clone of the wiki](/content/contributing_to_tech2wiki/cloning_the_repo.html)
*   A text editor, for example [Visual Studio Code](https://code.visualstudio.com)
*   Ruby, the programming language that the website is built with. GitHub uses version 3.3, so that is the safest choice.

You only install Ruby once. Choose your system:

*   [Windows](#installing-on-windows)
*   [Linux](#installing-on-linux)
*   [macOS](#installing-on-macos)

## Installing on Windows

1.  Go to the [RubyInstaller downloads](https://rubyinstaller.org/downloads/).
2.  Download __Ruby+Devkit 3.3__ (x64). The website recommends a newer version, but 3.3 is the one that GitHub uses.
3.  Run the installer and keep all default options.
4.  Leave `Run 'ridk install'` switched on in the last window. A black window opens.
5.  Choose `MSYS2 and MINGW development toolchain`, and press `Enter`.
6.  Open a __new__ Command Prompt and enter:

    ```
    gem install bundler
    ```

Continue with [Starting the wiki](#starting-the-wiki).

## Installing on Linux

These steps are for Ubuntu and Debian. For other distributions, see the [Jekyll documentation](https://jekyllrb.com/docs/installation/other-linux/).

1.  Install Ruby and the build tools:

    ```sh
    sudo apt-get install ruby-full build-essential zlib1g-dev
    ```

2.  Have extra software installed in your home folder, so that you don't need `sudo` for it:

    ```sh
    echo 'export GEM_HOME="$HOME/gems"' >> ~/.bashrc
    echo 'export PATH="$HOME/gems/bin:$PATH"' >> ~/.bashrc
    source ~/.bashrc
    ```

3.  Install Bundler:

    ```sh
    gem install bundler
    ```

Continue with [Starting the wiki](#starting-the-wiki).

## Installing on macOS

Don't use the Ruby version that comes with macOS. Install a separate one with [Homebrew](https://brew.sh).

1.  Install Ruby 3.3:

    ```sh
    brew install chruby ruby-install
    ruby-install ruby 3.3
    ```

2.  Follow the [Jekyll documentation for macOS](https://jekyllrb.com/docs/installation/macos/) to use this version in your terminal.
3.  Open a new terminal and enter `ruby -v`. It must show version 3.3.
4.  Install Bundler:

    ```sh
    gem install bundler
    ```

## Starting the wiki

1.  Open a terminal, or the Command Prompt on Windows, and go to the folder of the wiki:

    ```sh
    cd tech2wiki-website
    ```

2.  Install the software that the wiki needs. You only have to do this the first time, and it takes a few minutes:

    ```sh
    bundle install
    ```

3.  Start the wiki:

    ```sh
    bundle exec jekyll serve
    ```

4.  Wait until you see `Server running`.
5.  Open `http://127.0.0.1:4000` in your browser.

Keep the terminal open while you are working. Press `Ctrl+C` in it to stop.

## Looking at your changes

1.  Change a file and save it.
2.  Wait until the terminal shows `done`.
3.  Reload the page in your browser.

## What do you check?

*   Is your page in the menu, in the right place?
*   Are all lists, tables and images shown correctly?
*   Do your links work?
*   Is the page easy to read in a narrow window, as on a phone?

## You still see the old version

To save time, the wiki only rebuilds the pages that have changed. It sometimes misses a change, for example if you change a title or save many files at once. Stop the wiki with `Ctrl+C` and rebuild everything:

```sh
rm -f .jekyll-metadata
bundle exec jekyll serve
```

On Windows, use `del .jekyll-metadata` for the first line. Then reload the page with `Ctrl+Shift+R`, or `Cmd+Shift+R` on macOS.

## It doesn't work

| Message or problem | Solution |
| --- | --- |
| `bundle: command not found` | Open a new terminal. If that doesn't help, repeat `gem install bundler`. On Linux, also check step 2 of the installation. |
| `Could not locate Gemfile` | You are in the wrong folder. Go to the folder of the wiki first. |
| `GemNotFound` | Enter `bundle install` again. If that doesn't help, enter `bundle update`. |
| `Address already in use` | The wiki is already running in another terminal. Stop it there. |
| A message about `faraday-retry` or `GitHub API authentication` | You can ignore this. The wiki works normally. |
| `ERROR ... not found` with the name of an image | The image is missing, or its name is spelled differently on the page. |

Do you still have a problem? [Ask your question on GitHub]({{ site.repo }}issues), and copy the complete message.

## Next step

Is everything correct? Then [save and send in your change](/content/contributing_to_tech2wiki/branching_strategy.html#step-3-save-your-change).
