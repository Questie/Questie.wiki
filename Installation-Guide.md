# **Looking to install the Questie WotLK alpha?** You can follow the [guide here](https://github.com/Questie/Questie/wiki/How-to-follow-the-Wotlk-development-branch). Expect bugs. You can report them on Discord or [here on Github](https://github.com/Questie/Questie/issues/new/choose).

# How to install Questie for Classic (TBC, Era, WotLK)

This little guide should help you to get Questie up and running.

## 1. Download the [latest release](https://github.com/Questie/Questie/releases/latest)

<a href="https://github.com/Questie/Questie/releases/latest"><img src="https://user-images.githubusercontent.com/15526476/130307193-a6d65938-bf7e-42ba-a498-88f75f1c4270.png" alt="Step 1" height="350"/></a>

## 2. Extract the .zip file

Use any extraction tool you want. In the image below 7-zip was used to extract the zip, but Windows can do it on it's own as well.

On a Mac you can simply double click the zip file and you get the Questie folder right next to the zip.

<img src="https://user-images.githubusercontent.com/33514570/63881514-4d5f9100-c9d0-11e9-9c9a-aa5eff9617b9.png" alt="Step 2" height="420"/>

## 3. Copy the extracted Questie folder to your AddOns folder

You can find your AddOns folder in: "`World of Warcraft/_classic_/Interface/AddOns`"

<img src="https://user-images.githubusercontent.com/33514570/63882116-9ebc5000-c9d1-11e9-93ba-0b0f08ac6378.png" alt="Step 2" height="200"/>

### Finding the folder where WoW Classic is installed

Open your Battle.net Launcher, go to "**World of Warcraft Classic**" or "**Burning Crusade Classic**" -> "**Options**" -> "**Show in Explorer**" _("**Reveal in Finder**" on macOS)_

<img src="https://user-images.githubusercontent.com/15526476/118799768-66446000-b89f-11eb-92b2-157943382566.png" alt="Battle.net launcher" height="400"/>


### Important
It should now be "`World of Warcraft/_classic_/Interface/AddOns/Questie/`" and in that "Questie" folder should be a lot of files. **Make sure there is no extra folder (e.g. "`/AddOns/Questie-v4.0.10/Questie`" is NOT correct)**

```diff
+ ✔️ World of Warcraft\_classic_\Interface\Addons\Questie\Questie.toc 

- ❌ World of Warcraft\_classic_\Interface\Addons\Questie\Questie\Questie.toc 

- ❌ World of Warcraft\_classic_\Interface\Addons\Questie-b3\Questie.toc 
```

## 4. Restart WoW if you're currently logged in!

New Addons are only loaded when WoW is completely restarted.

## 5. You're done!
