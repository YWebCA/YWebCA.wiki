# Install Fest

## Open your computer
1. On the welcome screen, select United States
2. On Select your keyboard, select US
3. On Select your wifi, select any visible network starting with **EC** and use the password `6082571436`
4. For transfer information to this mac, select **Don't transfer any information now**
5. For sign in with Apple ID, choose to not sign in
6. Prompt Skip
7. Accept the term and conditions
8. Create your user for this computer
9. Skip registering

## Create another Admin for this computer
1. On the left side of the menu bar click the (apple) icon
2. Click **System Preferences**
3. Click **Users & Groups** in the window that comes up, the first item in the fourth row
4. Click the lock in the lower left corner
5. In the dialogue that pops up, enter your password to enable changes to your preferences
6. On the left side of the window there is a list of users consisting solely of the user you just created
7. Click the plus sign found on the bottom of that list
8. In the drop down dialogue that follows enter/select the listed information for the following items:
    * **New Account**: Adminstrator
    * **Full Name**: `YWCA`
    * **Account Name**: `YWCA`
    * **Password**: Use Seperate Password
    * **Required**: `If every porkchop were perfect, we wouldn't have hot dogs!`
    * **Verify**: `If every porkchop were perfect, we wouldn't have hot dogs!`
    * **hint**: `Tiny floating whale!`
    * Hit the **Create User** button

## Open up the terminal and Install Package Managers and A new Terminal
0. Copy and paste the following command `xcode-select --install`
1. Find and open the default OS X Terminal application
    * Start launchpad by any of the following:
        * Doing a 3 finger pinch on your trackpad
        * Clicking launchpad's "rocket ship" icon in the dock
        * Click the "magnifying glass" on the right side of the menu bar and type `launchpad` and hit the &#9166; [Return] key
    * Type `terminal`
    * Hit the &#9166; [Return] key
    * Hit the **install** button on the dialog
2. Copy and paste the following into the terminal: `curl -L http://install.ohmyz.sh | sh`
3. When prompted, click **Install**
4. When the install completes, click **Done** and return to the terminal
5. Copy and paste the following into the terminal: `ruby -e “$(curl -fsSL https://raw.githubusercontent.com/HomeBrew/install/master/install)”`
6. When prompted hit &#9166; [Return] to confirm, then enter your password (Note: on the commandline, when entering your password no characters will be shown. Your password will be invisible)
7. Copy and paste the following into the terminal: `brew install caskroom/cask/brew-cask`
8. Type the following command into the terminal: `brew cask install iterm2`
9. Install Node
    * Copy and paste the following line to the terminal: `brew install node --without-npm`
10. Install NPM
    * Copy and paste the following line to the terminal: `curl -L https://www.npmjs.com/install.sh | sh`
11. Close the terminal by holding &#8984; [Command] and pressing the [q] key

## Install Other Software
1. Find and open iTerm2:
    * Start launchpad by any of the following:
        * Doing a 3 finger pinch on your trackpad
        * Clicking launchpad's "rocket ship" icon in the dock
        * Click the "magnifying glass" on the right side of the menu bar and type `launchpad` and hit the &#9166; [Return] key
    * Type `iTerm2` and hit the &#9166; [Return] key
2. Install the listed software with the following `brew` commands:
    * Postgres: `brew install postgresql`
    * wget: `brew install wget`
3. Install the listed software with the following `brew cask` commands:
    * Chrome: `brew cask install google-chrome`
    * Google Drive: `brew cask install google-drive`
    * Anvil, Pow: `brew cask install anvil`
    * Slack: `brew cask install slack`
    * Sublime Text 2: `brew cask install sublime-text`
    * Alfred: `brew cask install alfred`
    * Dash: `brew cask install dash`
    * Cheatsheet: `brew cask install cheatsheet`

## Setup Software

### Setup Alfred
1. Start launchpad by any of the following:
    * Doing a 3 finger pinch on your trackpad
    * Clicking launchpad's "rocket ship" icon in the dock
    * Click the "magnifying glass" on the right side of the menu bar and type `launchpad` and hit the &#9166; [Return] key
2. Type `alfred pref` and hit the &#9166; [Return] key
3. In the window that comes up enter/select the following information for the listed items
    * **Startup**: Check **Launch Alfred at Login**
    * **Alfred Hotkey**: &#x21E7;&#x2318;Space (This is done by selecting the box and hit those keys in combination)
4. Click the **Features** tab at the top of the window
5. Select the **Terminal / Shell** item on the list on the left
6. Select **iTerm2** for the **Application** item.
7. Close the Alfred Preferences window by holding &#8984; [Command] and pressing the [q] key
8. Start launchpad by any of the following:
    * Doing a 3 finger pinch on your trackpad
    * Clicking launchpad's "rocket ship" icon in the dock
    * Click the "magnifying glass" on the right side of the menu bar and type `launchpad` and hit the &#9166; [Return] key
9. Type `alfred 2` and hit the &#9166; [Return] key
10. Hit hold &#x21E7; and &#x2318; then hit the [Space] key
11. Type `>brew cask alfred link` into Alfred

### Setup Dash
1. Hit hold &#x21E7; and &#x2318; then hit the [Space] key
2. Type `Dash` into Alfred and hit the &#9166; [Return] key
3. Hold the &#8984; [Command] and hit the [,] key
4. For **Startup** check the **Launch Dash at Login** box
5. For **Global search shortcut** click the **Click to record shortcut** box and then hold &#x2325 [alt/option] and hit the [space] key
6. For **Search using selected text** click the **Click to record shortcut**
7. Click **okay** on the dialog that comes up
8. Click the **add shortcut** button located next to the selected **Look Up in Dash** item in the list
9. Hold the &#x21E7; [Shift] and &#x2325 [alt/option] keys and hit the [space] key to record that hotkey
10. Click back to the Dash preferences window
11. Select the **Downloads** tab
12. Type `javascript` into the search box and click the **Download** button next to the **JavaScript** item below
13. Type `html` into the search box and click the **Download** button next to the **HTML** item below
14. Type `css` into the search box and click the **Download** button next to the **CSS** item below
15. Type `jquery` into the search box and click the **Download** button next to the **JQuery** item below
16. Type `git` into the search box and click the **Download** button next to the **GIT** item below
16. Type `bootstrap` into the search box and click the **Download** button next to the **Bootstrap 3** item below

### Setup Cheatsheet
1. Type `cheatsheet` into Alfred and hit the &#9166; [Return] key
2. When prompted to, click **Open System Preferences**
3. Click the lock in the lower left corner
4. In the dialogue that pops up, enter your password to enable changes to your preferences
5. Click the check box next to CheatSheet in the righthand list so that it is checked
6. Close system preferences
7. Hold down the &#8984; [Command] key
8. Click the gear in the lower left corner of the window that pops up
9. If there is a **Launch at Login** option on the menu that pops up, assure it has a check mark near it
10. If it does not, click the option **Launch at Login**

### Setup Sublime Text

#### Install Package Control
1. Type `Sublime` into Alfred and hit &#9166; [Return]
2. Hold &#8963; [control] and press ` [grave]
3. Copy and paste this into the space that appears
```
import urllib2,os,hashlib; h = 'eb2297e1a458f27d836c04bb0cbaf282' + 'd0e7a3098092775ccb37ca9d6b2e4b7d'; pf = 'Package Control.sublime-package'; ipp = sublime.installed_packages_path(); os.makedirs( ipp ) if not os.path.exists(ipp) else None; urllib2.install_opener( urllib2.build_opener( urllib2.ProxyHandler()) ); by = urllib2.urlopen( 'http://packagecontrol.io/' + pf.replace(' ', '%20')).read(); dh = hashlib.sha256(by).hexdigest(); open( os.path.join( ipp, pf), 'wb' ).write(by) if dh == h else None; print('Error validating download (got %s instead of %s), please try manual install' % (dh, h) if dh != h else 'Please restart Sublime Text to finish installation')

```
4. Close Sublime by by holding &#8984; [Command] and pressing the [q] key

#### Install Markdown Preview 

## Setup Chrome and the Internet

### Create a new GMail Account
1. Go to [accounts.google.com/signup](http://accounts.google.com/signup)
2. Filling the details, making sure to use a username of [your first name].[your last name]

### Setup Chrome

### Get Chrome Extensions
1. Get the [Google Cast Extension](https://chrome.google.com/webstore/detail/google-cast/boadgeojelhgndaghljhdicfkmllpafd?hl=en)
2. Get the [Harvest Time Tracker](https://chrome.google.com/webstore/detail/harvest-time-tracker/fbpiglieekigmkeebmeohkelfpjjlaia)

### Show Your Bookmark Bar and Add Bookmarks
1. In the top-right corner of the browser window, click the &#9776; [Chrome menu].
2. Select Bookmarks > Show Bookmarks Bar.
3. Add the following shortcuts by right clicking the bookmarks bar and selecting **Add Page...** then add  the listed information:
    * **Name**: `GMail` **URL**: `https://mail.google.com`
    * **Name**: `Calendar` **URL**: `https://calendar.google.com`
    * **Name**: `YWCA Wiki` **URL**: `https://github.com/YWebCA/YWebCA/wiki/`
    * **Name**: `MDN JavaScript Docs ` **URL**: `https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference`
    * **Name**: `MDN HTML Docs` **URL**: `https://developer.mozilla.org/en-US/docs/Web/HTML/Element`
    * **Name**: `MDN CSS Docs` **URL**: `https://developer.mozilla.org/en-US/docs/Web/CSS/Reference`

### Create A GitHib Account
1. Go to [GitHub](https://github.com)
2. Click the **Sign up**
3. Enter your information including the GMail account you made for this class and click the green button to continue
4. Assure the free plan is chosen and click the next green button
5. Add the following shortcuts by right clicking the bookmarks bar and selecting **Add Page...** then add  the listed information:
    * **Name**: `GitHub` **URL**: `https://github.com`
    * **Name**: `GitHub Profile` **URL**: `https://gitHub.com/[You Github User Name Here]`
6. Go to GMail. Find the email **[GitHub] Please verify your email [Your Email]**, and click the link inside

### Create a Gravatar Account

### Join Slack

### Join Trello
1. Add the following shortcuts by right clicking the bookmarks bar and selecting **Add Page...** then add  the listed information:
    * **Name**: `Trello` **URL**: `https://trello.com/`

### Join Harvest
1. Add the following shortcuts by right clicking the bookmarks bar and selecting **Add Page...** then add  the listed information:
    * **Name**: `Harvest` **URL**: `https://ywebca.harvestapp.com/`

## Setup Google Drive

