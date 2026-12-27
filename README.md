<p align="center">
  <img src="assets/project-cover.png" alt="Gran Saga Localizer" width="460">
</p>

[![Português BR](assets/pt.svg)](README.pt-BR.md) [![English](assets/en.svg)](README.md) [![Español](assets/es.svg)](README.es.md)

# Gran Saga Localizer

**COMMUNITY TRANSLATION · PT-BR / ENGLISH / ESPAÑOL · WINDOWS X64**

`v2.0.3 PREVIEW` · `GRAN SAGA RU / 4GAME CIS` · `TRANSLATION IN REVIEW`

[**DOWNLOAD v2.0.3 — COMPLETE ZIP (14.3 MB)**](https://github.com/DridTy/GranSaga-Language-Launcher/releases/download/v2.0.3/GranSagaLocalizer-v2.0.3-preview.zip) · [RELEASE NOTES](https://github.com/DridTy/GranSaga-Language-Launcher/releases/tag/v2.0.3) · [GAMEBANANA](https://gamebanana.com/tools/24612)

Follow the story of **Gran Saga RU** in Brazilian Portuguese, English or Spanish. The Localizer translates dialogue, dialogue history, cutscene subtitles and parts of the interface while preserving your chosen voice language. Requires the official Russian client installed through [4game](https://ru.4game.ru/gransaga/).

## What's new in v2.0.3

- **Expanded Brazilian Portuguese translation:** 1,503 new text entries across 17 data tables, including story summaries, quest objectives, events and summoning dialogue.
- **Offline Quest Book:** advanced search for the existing episode summaries and glossary.
- **Automatic background updates:** checks GitHub at startup and every six hours while signed in, using Windows Task Scheduler.
- **Restoration and compatibility:** new **Restore Russian** button, automatic cleanup of earlier translation files, and improved installation, backup and recovery systems.
- Interface improvements and translation fixes. English and Spanish remain available in the same ZIP.

In v2.0.0, Spanish was introduced alongside PT-BR and English, with an offline Quest Book featuring 312 episode summaries and 31 glossary terms per language.

## Install or update

> **Compatibility:** Gran Saga RU (4game CIS), version `1.1.0.162217.874639` · Windows x64 · .NET Framework 4.8.

1. Download the [complete v2.0.3 ZIP](https://github.com/DridTy/GranSaga-Language-Launcher/releases/download/v2.0.3/GranSagaLocalizer-v2.0.3-preview.zip) and extract everything into a permanent writable folder outside the game. Close any older Localizer first.
2. Launch the game through 4game at least once, finish the initial downloads, leave the in-game text language set to **Russian**, and close the game.
3. Run `GranSagaLanguages.exe`. If necessary, browse to the folder containing `GranSaga.exe` and `ProjectR` and check the installation again.
4. Select **Português BR**, **English** or **Español**, click **Apply / Aplicar** and wait for the installed language to appear in green.
5. Close the Localizer and launch the game through 4game.

Keep all extracted files together. GitHub's automatically generated **Source code** archives are not the installer.

**ZIP SHA-256 (published with the release):** `acf06eafbdf541c4c62f16f84bb4217621d1cf86fcd40b84a146c39c6bbe027f` · [checksum file](https://github.com/DridTy/GranSaga-Language-Launcher/releases/download/v2.0.3/GranSagaLocalizer-v2.0.3-preview.zip.sha256).

## Updating or restoring

The Localizer checks GitHub at startup and every six hours while signed in. It verifies the published ZIP SHA-256 and executable version before updating. Close the Localizer if it is in use to allow the update. **Auto-update** can be disabled, including before moving or deleting the folder. Updating the launcher does not apply the translation to the game; use **Apply** with the game closed.

Use **Restore Russian** with the game closed to remove recognized translation files and set the text back to Russian, preserving voice settings. No prior application of the preview is required. Keep your backups: the Localizer only cleans up recognized files at the expected locations; use **Recover** if an operation was interrupted.

After a game update, check the detected version and look for a compatible release. Avoid combining text mods.

## Coverage and feedback

This preview was tested in isolated copies; in-game validation of v2.0.3 is still pending. The 17 extra tables apply to PT-BR only. Some translations are machine-generated and still under review. Menus, objectives, summaries and loading tips may remain in Russian. In Spanish, some labels may appear in English or overlap. The offline Quest Book is independent of the in-game summaries.

[Report a problem](https://github.com/DridTy/GranSaga-Language-Launcher/issues) with your game version, Localizer version, selected language, and screen or episode. A screenshot without personal information helps locate the issue.

[All releases](https://github.com/DridTy/GranSaga-Language-Launcher/releases) · [GameBanana](https://gamebanana.com/tools/24612)

Unofficial community project by **DridTy**, not affiliated with Gran Saga, NPIXEL or 4game. The game and its original assets belong to their respective owners.
