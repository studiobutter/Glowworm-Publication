# Changelogs

## v0.1.32-preview

I'm still working on something big. A new upcoming feature soon, hopefully by the end of December. No promises. 
New Feature Disclaimer: New feature uses AI as a tool-assist to code (due to my inability to understand C#) to make this feature come alive. However, Images, UI and other Media assets are human-handmade, Agents were use to speed-up the development as per instructions. All code, assets are reviewed by me before published. (including me writing this patch note). Official assets belongs to HoYoverse. All rights reserved.

Anyway, This is a minor patch that I should have notice when there were metadata changes. However, this patch should fix it.

- Minor patch: Changes to ZZZ Metadata endpoint.

## v0.1.31-preview - Ruins

This version introduce an announcement banner for app announcement. This is our way to communicate to users what's new and what's need your attention.

Other:
- Update all NuGet Packages

## v0.1.30-preview - Ruins

This update contain minor changes to the UI. For Preview users, this update is optional. For Stable user, v0.1.30 is a mandatory update to all users. Please update as soon as possible

## v0.1.28-preview - Handing off Beyond Data

This build contain changes to how Glowworm handles getting metadata as well images. Going forward, Glowworm will be relying on [Snap.Metadata](https://github.com/SnapHutaoRemasteringProject/Snap.Metadata) for getting Miliastra Wonderland Gacha Data as well [nanoka.cc](nanoka.cc) for getting image icons. 

As this is a Significant change, we urge user that still on v0.1.26 to update to version v0.1.28 or later today when Genshin Impact v7.2 releases. For testers, you will be getting the update first before Game Maintenance.

After v7.2, I'll be closing down my own Metadata in 21 days (phase 2 of Genshin v7.2) to clear up any data in Cloudflare. Metadata will not be updated starting v7.2. Any Image Icons as well metadata will not be avaliable after v7.2 is released. Please update to v0.1.28 as soon as possible. 

## v0.1.27-preview - Preparing for Migration

This build is released for testers to check out the new UI changes. The next version will contain endpoint changes on how we process data.

- [imp] New Tab View using Native `TabView` from Windows WinUI 3
- [fix] System non-client drag layer was intercepting clicks before they reached the app layer.

## v0.1.26-preview - Mainly maintenance

- [fix] Crashing when waking up from Hibernation
- [fix] Tray Icon disappears in taskbar after restarting Windows Explorer
- [imp] Refactor ZZZ Gacha Metadata, it now account for Server Timezone Correctly instead of relying on official minor incorrect data

## v0.1.25-preview - More bug fixes and improvements

- [fix] Fix inconsitency in [#24](https://github.com/studiobutter/Glowworm/issues/23)
- [fix] Text Overflow in About settings
- [fix] MW Gacha Data not getting all when selecting update all.

## v0.1.24-preview - bug fixes and improvements

- [fix] Window Name for UIGF v4.2a Import Export
- [fix] Update HSR URL
- [imp] Improve Cache clearing by pointing the whole folder instead of a single file

## v0.1.23-preview - Welcoming the First Generation Void Hunter in ZZZ

In this version, we added support for ZZZ for XBOX PC. Glowworm will now work with this version and you can do most of the things you can with the official PC version except for one issue. We discovered that the XBOX version for ZZZ after taking an in-game screenshot, the screenshots are not saved even if the game said saved to album. We tried to track down where but we haven't found how. As for now you can use the built-in Glowworm Screenshot management and screenshot function to take in-game screenshot. Anyway, here are the changes:

- [imp] Added ZZZ for XBOX PC support.
- [fix] (CN Only) Getting Gacha Web now use the same fix as the last version.
- [fix] `data_2` When having issue with Gacha Cache file, the app asks to delete the file so the game can recreate the file but was unable to launch Explorer due to pointing at a nonexistent location. This has been fixed.
- [fix] UX: Added an indicator line to tell which game you on. (Why did it took me 23 version later to add it?????)
- [imp] Improve the Gacha Rate UP for ZZZ new Gacha pool.

## v0.1.22-preview - EMERGENCY HOTFIX

- [fix] Genshin Gacha Log not imported (Priority)
- [fix] Better Gacha Import for ZZZ
- [fix] UI Button location for Refresh Network Location Backup

## v0.1.21-preview - Backup anywhere!

- [feat] Improved Backup Function, now detect Cloud Folders (Except Google Drive), and Network Drives.
- Cleanup unused Database data
- [imp] UI Improvements
- [imp] Improve importing Gacha Data from UIGF for Beyond Data.
- [feat] Add Syncing Function for backing up App Setting and Gacha Data.
- [imp]: Minor UI Tweaks
- [maint] Update .NET packages, migrating from deprecated, now vulnerable dependency to the alternative amd safe dependency.

## v0.1.20-preview - MANDATORY UPDATE

This update contains clean of unused function as well contain clean up of any unused data in the database.

- [fix] Steam ZZZ unable to get Gacha Data.
- [imp] Code Clean up and Database Clean up.

## v0.1.19-preview - Support for ZZZ on Steam and QOL

- [feat] Support for ZZZ on Steam
- [imp] You can now change where to save MW Profile Pictures
- [imp] Make Cloud Game as a seperate dedicated tabs.
- [rm] Remove Cloud Game Screenshot "piggybacked" onto the full game function
- [fix] Google Play and Epic Games version missing features
- [dev] App Screenshot (Contributors can build and debug the app in Visual Studio or VS Code with C# extension, while Debugging, press F12 to take a screenshot of the app without the Windows Background)
- [imp] Improve Icon Loading when Windows was unlocked or waken from Sleep/Hibernation
- [imp] Improve UI Navigation when using Keyboard only
  - Gacha Log and MW Gacha Log Split button now can be choose separately when tabbing
  - Game Tab region switching instruction is now a button instead a hover icon.

## v0.1.18-preview

I got Crowdin up and running but Crowdin will be not available the same time until the app is publicly announced. It will take a while for me to announce the app due to other plans for another project. Stay tuned for that.

- [loc] Localization refresh across the app. Translation is now complete for Vietnamese, Japanese, Korean and Chinese Simplified and Traditional.
  - Removed zh-HK, this is to keep the consistancy with Gacha Log official supported languages. 
  - Clean up unused strings.
  - If you found any area with missing strings, please contact me.
- [imp] Refined UI components. 
  - Added a tooltip about switching game regions. 
  - Game tab will now show the region you currently/previously on.
  - Added a refresh button to rescan installed games.

## v0.1.17-preview

- [fix] Added System Tray Icon
- [imp] Improved Screenshot Logic

Backend has a minor change, App delta patching is not possible at this time and require a full patching. This does not affect your use of the app and you can update normally.

I initally plan to add Controller Screenshot support, but due to certain latest Windows Update messing up the Controller logic, the said function will not be shipped. This also affected the existing Screenshot function built in Starward so if you can use that launcher's screenshot function, please don't update Windows unless it's required.

Also I were initally plan to add Controller UI for this app for use of Handheld controllers but due to WinUI 3 nature, it's currently not possible to be added.

That's all. If everything goes according to plan, the project will be soon localized and be released in v0.1.18 stable and preview. See ya.

## v0.1.16-preview

- [imp] Added System Tray function. It's there for using "Screenshot functions"

## v0.1.15-preview

- [imp] Rounded Corners for MW PFP Page
- [rm] Set as User Account Profile Picture

## v0.1.14-preview

- [imp] Added a Page to Backup and view Miliastra Wonderland Profile Pictures
- [fix] Missing Icons for Image Viewer
- [fix] STandardize location to save MW Metadata

## v0.1.13 - Emergency Hotfix

If you only use GitHub update, Please reinstall the app. it will fix the Update Size issue

- Fixes GitHub unable to pull the update correctly

## v0.1.11-preview and v0.1.12-preview

This will be the last preview update to be using the old Velopack update, we recently switched to a new system. If you are on Cloudflare Update, please reinstall the app or download and replace the portable app with the current one.

I'll be also stop pushing nupkg to GitHub Releases and instead will only pushing Portable and Setup Packages

- Update to use the new Velopack Endpoint.
- Fix Markdown Rendering

## v0.1.10-preview

Refactoring Code

## v0.1.9-preview

Clean up dependencies.

## v0.1.8-preview

Fix rendering issue when trying to render release notes

## v0.1.7-preview

Switches to use our Cloudflare Image Provider instead of using a third-party one.

## v0.1.6-preview

- Made backdrop darker
- Improved Markdown rendering

## v0.1.5-preview

Hi there, never thought I would be publishing a Windows App till now. 

<img width="256" height="256" alt="logo" src="https://github.com/user-attachments/assets/ca56c857-869b-475b-a59d-d947dec0f17e" />

This is Glowworm, a spin off companion app from [Scighost/Starward](https://github.com/Scighost/Starward), This was made so to fix many issue that Starward has alongside making a companion app instead of a full launcher replacement of HoYoPlay.

Features: 
- Screenshot Management (Well obviously just a direct copy, nothing changes)
  - But with Cloud Client Support (Yeah this is new, you can now back up your screenshots from Genshin or ZZZ Cloud)
- Gacha Log Improvements:
  - Update to support [UIGF v4.2a](https://uigf.org/) (Please note that v4.2a is an unofficial version due to it missing supported export for ZZZ export of the new anniversary banners)
  - Improve and fix bug that prevented getting Gacha URL/Data from Zenless Zone Zero
  - Support getting Gacha data from Genshin Impact - Cloud and Zenless Zone Zero - Cloud Official PC Client on top of getting Gacha data from Cloud Web
  - Enable UIGF Importing and exporting for Genshin Impact - Miliastra Wonderland Odes
  - Support Genshin Impact for Google Play and all HoYoverse games for Epic Games

Future plan: I'm planning to work on making a Card Generator that generate a card that you can export and share with others. On top of that, in the future I'm thinking allowing Gacha Data Syncing to sync your data from your PC to Google Drive or our proprietary Gacha Log service which allow you to access the data on every devices from iOS, Android, PC and macOS (if HoYo ever bring Mac support to their games) and uh... Linux? Oh gosh what have I done. 

Web app will be a combination of Star Rail Station, zzz.rng.moe, Paimon.moe, Stardb.gg combined in a website and synced with the app. So expect something like that soon. 

Welp, I yapped too much, so I'll let you guys experience the app initial release. Have fun!