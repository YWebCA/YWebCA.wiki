# Getting Started with GitHUb

Source code management (SCM) and version control are ubiquitous and necessary tools for any development environment, for any project that might take more than an hour or a single draft. We've already experienced a bit of cloud syncing and revision control with Google Drive, but now it's time to bring out the big guns with Git.

Git has your back. But Git can also be very frustrating and take years to master because of its power and complexity. Plus, it requires a strong grasp of command-line navigation. This can all be quite intimidating. So let's add another layer of complexity: GitHub.

GitHub is an online community where people can publicly (and privately) manage their Git repositories for the benefits of cloud security and collaboration. While this piles on more features, GitHub has done a wonderful job of providing many tools for visualizing the state of your code and managing all the things you can do with a GUI.

Even better news: GitHub has released a desktop tool for Mac that lets you do a lot of Git things without having to fuss with the command line. While you will eventually need the command line to clean up the messes that inevitably happen, the application should be good enough for us to get started.

## Get yourself a GitHub account

Pop on over to [github.com](http://github.com) and sign up for an account. Please pick your handle (username) carefully. As a developer, your GitHub handle is the way by which a lot of the community will know you. It should reflect your professional Internet persona. And if you have a Twitter account, you might consider matching your GitHub and Twitter usernames so it's easier for people you meet in meatspace to find you. It's totally valid to use some or all of your real name in your GitHub handle.

## Get Git (installing GitHub for Mac)

1. Visit [GitHub for Mac](https://mac.github.com/).

    ![Screenshot: download GitHub for Mac](https://github.com/adorableio/YWebCA/wiki/images/git1.jpg)

2. Find the installer in your Downloads folder and unzip it.

    ![Screenshot: unzip installer](https://github.com/adorableio/YWebCA/wiki/images/git2.jpg)

3. Launch the installer.

    ![Screenshot: launch the installer](https://github.com/adorableio/YWebCA/wiki/images/git3.jpg)

    If this window appears, click through it.

    ![Screenshot: approve open](https://github.com/adorableio/YWebCA/wiki/images/git4.jpg)

4. Let GitHub for Mac move itself to your Applications folder.

    ![Screenshot: move to Applications folder](https://github.com/adorableio/YWebCA/wiki/images/git5.jpg)

5. Sign into GitHub for Mac with your GitHub account. (I couldn't get the application to forget me, so I don't have screenshots for this.)

## Get the YWeb repo

Our GitHub repository (aka "repo") is full of code demos and project starter files and will soon be full of the projects you will create in this class.

An immediate benefit of being set up with Git even though you don't know it very well right now is so you can have a local copy (aka "clone") of the YWeb repo on your machine, and, if I make any changes to it, you can pull those changes with a single click.

1. To get started, visit [the YWebCA repo on GitHub](https://github.com/adorableio/YWebCA).

    Points of interest:

    ![Screenshot: highlights of the GitHub repo](https://github.com/adorableio/YWebCA/wiki/images/git6.jpg)

    1. You can always get back to the repo's root directory by clicking this breadcrumb.

    2. The wiki actually lives on GitHub as a part of the repo.

    3. To change branches (i.e. to look at the different active, in-progress versions of the repo) use this drop-down menu.

2. Click the "Clone in Desktop" button (#4 in the screenshot above).

4. Let Chrome launch GitHub for Mac.

    ![Screenshot: approve open](https://github.com/adorableio/YWebCA/wiki/images/git7.jpg)

5. Fill out the menu as follows:

    ![Screenshot: cloning options](https://github.com/adorableio/YWebCA/wiki/images/git8.jpg)

    1. If your menu window doesn't look like mine, hit this button.

    2. Make sure you're in your home directory.

    3. If you haven't already, make a new folder and call it `git`.

    4. Navigate to your `~/git` folder.

    5. Call the repo `YWebCA`.

    6. Clone it!

6. Points of interest:

    ![Screenshot: highlings of GitHub for Mac](https://github.com/adorableio/YWebCA/wiki/images/git9.jpg)

    1. Select a repo to inspect.

    2. Sync this branch of this repo (pull remote changes and push local changes). **Do this periodically to make sure you're up to date.**

    3. Change branches.

    4. See more information about your branch/repo.

    5. Select a file to view the differences between your current state and the last state you committed--you don't have to worry about this for now. But know that this does *not* show the differences betweeen your local version and the remote version, so don't try to use it for that.

7. Your clone of the YWebCA repo now lives in `~/git/YWebCA`.

    ![Screenshot: YWebCA repo in Finder](https://github.com/adorableio/YWebCA/wiki/images/git10.jpg)
