# Install Fest

## Open your computer
1. On the welcome screen, select United States
2. On Select your keyboard, select US
3. On Select your wifi, select any visible network and use the password `6082571436`
4. For transfer information to this mac, select **Don't transfer any information now**
5. For sign in with Apple ID, choose to not sign in
6. Accept the term and conditions
7. Create your user for this computer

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
1. Find and open the default OS X Terminal application
    * Start launchpad by any of the following:
        * Doing a 3 finger pinch on your trackpad
        * Clicking launchpad's "rocket ship" icon in the dock
        * Click the "magnifying glass" on the right side of the menu bar and type `launchpad` and hit the &#9166; [Return] key
    * Type `terminal`
    * Hit the &#9166; [Return] key
2. Copy and paste the following into the terminal: `curl -L http://install.ohmyz.sh | sh`
3. Copy and paste the following into the terminal: `ruby -e “(curl -fsSL https://raw.githubusercontent.com/HomeBrew/install/master/install)”`
4. Copy and paste the following into the terminal: `brew install caskroom/cask/brew-cask`
5. Type the following command into the terminal: `brew cask install iterm2`
8. Install Node
    * Copy and paste the following line to the terminal: `brew install node --without-npm`
9. Install NPM
    * Copy and paste the following line to the terminal: `curl -L https://www.npmjs.com/install.sh | sh`
10. Close the terminal by holding &#8984; [Command] and pressing the [q] key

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
    * Chrome: `brew cask instal google-chrome`
    * Google Drive: `brew cask install google-drive`
    * Anvil, Pow: `brew cask install anvil`
    * Slack: `brew cask install slack`
    * Sublime Text 2: `brew cask install `
    * Alfred: `brew cask install sublime-text`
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

#### Install Markdown Preview 

## Setup Chrome and the Internet

### Create a new GMail Account

### Log In to Your GMail Account on Chrome

### Get Chrome Extensions

### Create A GitHib Account

### Join Slack

### Join Trello

### Join Harvest

## Setup Google Drive

