This page is out of date and left here to be updated later, please follow the default [Installation Guide](https://github.com/AeroScripts/QuestieDev/wiki/Installation-Guide)

<!-- While we have no proper releases for the Wotlk branch yet, you may want to track our [development branch](https://github.com/Questie/Questie/tree/wotlk-support), so here is how you do that. Expect bugs.

# 1. Downloading a zip

### Installing

1. Download https://github.com/Questie/Questie/archive/refs/heads/wotlk-support.zip
2. Extract it and change the folder name to `Questie`
3. Put the folder into `C:\Program Files (x86)\World of Warcraft\_classic_beta_\Interface\AddOns`
4. Start WoW and open the addon options from the character selection screen. Enable loading outdated addons.

### Updating

To update just delete Questie and repeat the installation procedure. The version behind the link above changes.

You can track when changes happen by watching [the commit history on Github](https://github.com/Questie/Questie/commits/wotlk-support) or by looking for updates on the `#github-updates` channel on our Discord that start with `[Questie:wotlk-support]`.

# 2. Using git

### Installing

1. Download and install [Git](https://github.com/git-for-windows/git/releases/download/v2.37.1.windows.1/Git-2.37.1-64-bit.exe).
2. Open the Windows Explorer and navigate to `C:\Program Files (x86)\World of Warcraft\_classic_beta_\Interface\AddOns`.
3. Right-click into the white area (not on a file) and select the "Git Bash Here" option.
4. In the window that opens enter the command `git clone https://github.com/Questie/Questie.git` and confirm by pressing the **Return** key.
    * You can paste text with right-click and selecting paste, or by pressing **Shift+Insert**.
    * After pressing **Return** there should be some text scrolling along the screen informing you about the download progress. Wait until you get a line with a prompt ($) again.
5. Enter `cd Questie` to change into the directory created by the previous command.
6. Enter `git checkout wotlk-support` to change to the development branch.
7. Start WoW and open the addon options from the character selection screen. Enable loading outdated addons.

### Updating

1. Open the Windows Explorer and navigate to `C:\Program Files (x86)\World of Warcraft\_classic_beta_\Interface\AddOns\Questie`.
2. Right-click into the white area (not on a file) and select the "Git Bash Here" option.
3. Enter `git pull` and confirm by pressing the **Return** key (you will either get a message about nothing changing or a list of changed files).

# Finding the folder where WoW Classic is installed

Open your Battle.net Launcher, go to "**Wrath of the Lich King Classic**", "**~~World of Warcraft Classic~~**" or "**~~Burning Crusade Classic~~**" -> "**Options**" -> "**Show in Explorer**" _("**Reveal in Finder**" on macOS)_

<img src="https://user-images.githubusercontent.com/15526476/118799768-66446000-b89f-11eb-92b2-157943382566.png" alt="Battle.net launcher" height="400"/>


### Important
It should now be "`World of Warcraft/_classic_beta_/Interface/AddOns/Questie/`" and in that "Questie" folder should be a lot of files. 
**Make sure there is no extra folder (e.g. "`/AddOns/Questie/Questie`" is NOT correct)**

```diff
+ ✔️ World of Warcraft\_classic_beta_\Interface\AddOns\Questie\Questie.toc 

- ❌ World of Warcraft\_classic_beta_\Interface\AddOns\Questie\Questie\Questie.toc 

- ❌ World of Warcraft\_classic_beta_\Interface\AddOns\Questie-wotlk-support\Questie.toc 
```
-->