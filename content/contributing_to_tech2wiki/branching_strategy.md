---
sort: 300
---
# Making and sending in a change

You never change the wiki directly. You make your change in a separate version, a _branch_, and then ask us to add it. This way you can't break anything, and several people can work at the same time.

## Overview

| Step | What you do |
| --- | --- |
| 1 | Make a branch |
| 2 | Change the pages |
| 3 | Save your change (_commit_) |
| 4 | Send it in (_push_ and _pull request_) |
| 5 | Clean up |

You need a [clone of the wiki](/content/contributing_to_tech2wiki/cloning_the_repo.html) first. Each step shows what to do in GitHub Desktop and on the command line. Choose one of them.

## Step 1: make a branch

Use one branch for one subject. Choose a name that shows what you are doing, in lowercase and with hyphens:

| Good | Not so good |
| --- | --- |
| `add-opel-corsa-lights` | `my-changes` |
| `fix-tech2win-links` | `test2` |

__GitHub Desktop__: click `Current Branch`, then `New Branch`, and enter the name.

__Command line__:

```sh
git switch main
git pull
git switch -c add-opel-corsa-lights
```

## Step 2: change the pages

1.  Open the file with a text editor. See [Folders and files](/content/contributing_to_tech2wiki/structure_of_repository.html) if you can't find it.
2.  Make your change. Read [how we write](/content/contributing_to_tech2wiki/technical_writing.html) first.
3.  [Look at the result](/content/contributing_to_tech2wiki/testing_changes_locally.html) in your browser.

## Step 3: save your change

A _commit_ is a saved step with a short description. Make one each time a part is ready. The description says what you did, for example "Add the DRL procedure for the Opel Corsa".

__GitHub Desktop__: check the list of changed files on the left, enter the description below it and click `Commit`.

__Command line__:

```sh
git status
git add content
git commit -m "Add the DRL procedure for the Opel Corsa"
```

`git status` shows which files you have changed. Check that there is nothing in the list that you don't want to send in.

## Step 4: send in your change

Your commits are still only on your own computer. With a _push_ you copy them to GitHub, and with a _pull request_ you ask us to add them.

__GitHub Desktop__:

1.  Click `Publish branch`.
2.  Click `Create Pull Request`. Your browser opens.

__Command line__:

1.  Send your branch to GitHub:

    ```sh
    git push -u origin add-opel-corsa-lights
    ```

2.  Open the link that appears in the terminal, or go to the [repository]({{ site.repo }}) and click `Compare & pull request`.

Then fill in the form on GitHub:

1.  Describe what you changed and why. Mention the car and software version if you tested a procedure.
2.  Click `Create pull request`.

Are you working on something big? Push your commits every day, even if you aren't finished. You then have a backup, and you can create the pull request later.

## What happens next?

Someone reads your change and may ask a question or suggest something. Do you want to change something else? Make another commit in the same branch and push it. The pull request is updated automatically.

After it has been accepted, your change is online within a few minutes.

## Step 5: clean up

You don't need the branch any more after your change has been accepted.

__GitHub Desktop__: choose the branch `main` and click `Fetch origin`. Then delete the old branch with `Branch` > `Delete`.

__Command line__:

```sh
git switch main
git pull
git branch -d add-opel-corsa-lights
```

## It doesn't work

| Problem | Solution |
| --- | --- |
| `Permission denied` or error 403 when pushing | You don't have write access yet, or you are signed in with another account. See [Before you start](/content/contributing_to_tech2wiki/cloning_the_repo.html#before-you-start). |
| GitHub doesn't accept your password on the command line | GitHub asks for a _personal access token_ there. GitHub Desktop is easier, because you sign in with your browser. |
| You made your change in `main` | Make a branch now. Changes that you haven't committed yet move along with you. |
| GitHub reports a _conflict_ | Someone else changed the same lines. Leave a message in the pull request, and we will help you. |
