![Ambition of the Ryuu Banner English logo with Rinrin, Touka and Aisha raising their weapons beneath the banner](banner.png)

# Shin Koihime † Musou -Kakumei- Ryuuki no Taibou English Patch

An unofficial English translation of *Ambition of the Ryuu Banner* (真・恋姫†夢想-革命- 劉旗の大望), the third game in BaseSon’s *Shin Koihime † Musou -Kakumei-* trilogy for Windows.

**v1.0 · English patch for the base game, including the main campaign, camp episodes, battles, and Extras.** [Optional add-on coverage](#optional-add-ons)

[![Download v1.0](download.svg)](https://github.com/Dern00/shin-koihime-musou-ryuuki-no-taibou-english-patch/releases/download/v1.0/Shin_Koihime_Musou_Ryuuki_no_Taibou_English_Patch_v1.0.zip)

## Hotfix for the official Ver. 2.0 game update

If you use BaseSon’s official Ver. 2.0 update, **keep `update01.int` and `update05.int` in the game folder**. The hotfix keeps the revised camp route and story corrections in English and adds 24 English battle titles to the save and load screens. Gallery is available from the start. Use **Unlock All** in the lower left to show all pictures and scenes, then turn it off to return to the entries you’ve earned.

[Download the Ver. 2.0 hotfix (110.3 KiB)](https://github.com/Dern00/shin-koihime-musou-ryuuki-no-taibou-english-patch/releases/download/v1.0/Ver2.0_Hotfix_Ryuuki_English_v1.0.zip) · [SHA-256 checksum](https://github.com/Dern00/shin-koihime-musou-ryuuki-no-taibou-english-patch/releases/download/v1.0/Ver2.0_Hotfix_Ryuuki_English_v1.0.zip.sha256)

1. Close the game and launcher. Install the full v1.0 English patch first if you haven’t already.
2. In the folder containing `ryuki.exe`, back up the full English `update99.int` (963,510,760 bytes) outside the game folder. **Rename the copy in the game folder to `update98.int`.** If that name is already in use, check which mod supplied it before proceeding.
3. Copy the small `update99.int` from the hotfix ZIP into the game folder. Keep both English archives alongside the official files.
4. To update the English manual, back up `html/manual/html/playguide.html` and copy the hotfix’s `html` folder into the game folder. Launch the game normally.

**Your folder should look like this**

Look for these two English patch archives in the folder containing `ryuki.exe`.

```text
update98.int    Full English patch (renamed)    963,510,760 bytes
update99.int    Ver. 2.0 compatibility hotfix   108,814 bytes
```

[Installation](#installation) · [Existing saves](#existing-saves) · [Removing the patch](#removing-the-patch) · [Report an issue](https://github.com/Dern00/shin-koihime-musou-ryuuki-no-taibou-english-patch/issues)

Earlier games in the trilogy: [Souten no Haou English Patch](https://github.com/Dern00/shin-koihime-musou-souten-no-haou-english-patch) · [Songo no Ketsumyaku English Patch](https://github.com/Dern00/shin-koihime-musou-songo-no-ketsumyaku-english-patch)

## Features

- English dialogue, narration, and choices across the 19-chapter campaign, all 170 camp episodes, *Otome Story*, and *Touka’s Battle*. Characters use their Japanese names.
- English lettering in illustrated story sequences and their Gallery stills, plus translated location banners, maps, signs, and character profiles.
- Localized battle briefings, deployment and officer review, formations, skill descriptions, combat dialogue, and results.
- Word wrapping for the dialogue box, backlog, and combat dialogue. Longer voiced passages use smaller type where needed to keep a speech in one box.
- English menus, settings, launcher controls, and an illustrated English manual. The opening and ending retain their original credits.

## Installation

1. Install the original Japanese Windows game and confirm it launches on your PC. Close the game and launcher, then back up your game folder and saves.
2. Download the **v1.0 patch ZIP** using the button above.
3. Extract the contents directly into the folder containing `ryuki.exe` and `bootmenu.exe`. Keep the `config` and `html` subfolders in place and allow files to be replaced.
4. If you use the official Ver. 2.0 update, apply the [Ver. 2.0 hotfix](#hotfix-for-the-official-ver-20-game-update) before launching. Open `bootmenu.exe` and choose **Launch Game**. The launcher keeps its original Japanese window title to find the registered installation. For a separate copy, start its own `ryuki.exe` directly.

The English manual is at `html/manual/index.html`. You can also reach it from the launcher’s **Manual** button through the Web Content page.

## Clicking through the opening scene

During the shooting-star sequence, clicking again while the screen is fading can shorten the transition to a brief white flash. This is normal behavior in the original, unpatched Japanese game as well. To see the full transition, click once to advance the finished line and let the next character appear before clicking again.

## Existing saves

The patch uses the original Japanese save folder. Existing saves can be loaded after installation. If you used the earlier local v1.0 ZIP, extracting this release over it also restores the correct launcher title.

## Optional add-ons

**The v1.0 ZIP does not include or unlock the official append (add-on) packs.** Those separately distributed files were unavailable for translation and testing. The base game itself contains the scenario scripts for two bonus stories, *Dawn Bath* and *Peach Blossoms by Night*. The patch includes English text for those scripts. Playback with the official add-ons installed is unverified.

## Removing the patch

To undo only the hotfix, close the game and launcher, move the small `update99.int` out of the game folder, and rename the full English `update98.int` back to `update99.int`. Restore the backed-up manual page if you replaced it.

Close the game and launcher. Restore your backed-up game folder, or reinstall the Japanese game into an empty folder. The game stores saves separately.

## Verification and feedback

The [v1.0 release](https://github.com/Dern00/shin-koihime-musou-ryuuki-no-taibou-english-patch/releases/tag/v1.0) includes the ZIP and its SHA-256 checksum. See the [validation notes](VALIDATION.md) for test coverage. When reporting a problem, include the chapter or menu, the steps to reproduce it, and a screenshot or short quote if available.

## Credits

Original game, story, artwork, music, and branding by **BaseSon** and their respective creators.
