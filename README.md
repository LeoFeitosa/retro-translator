# Retro Translator

Play retro console games translated into your language, on any Windows PC. Offline, on the CPU, nothing to install.

Website: <https://leofeitosa.github.io/retro-translator/>

Retro Translator runs the game in its own emulator, learns how the game writes its text and translates it, so the game
shows the translation with its own font, colours and animations. No ROM is included: you use your own.

## Consoles

| Console | Files | Status |
| --- | --- | --- |
| Mega Drive / Genesis | `.bin` `.md` `.gen` `.smd` | Supported |
| Master System | `.sms` | Supported |
| Game Gear | `.gg` | Supported |
| SG-1000 | `.sg` | Supported |
| Saturn | `.chd` `.cue` `.iso` | Partial: games that draw their text as sprites (tested: Shining Force III) |

## Download and play (Windows 10/11)

1. Open [Releases](https://github.com/LeoFeitosa/retro-translator/releases/latest) and download `retro-translator.exe`
   (every console), or the one for a single console: `retro-translator-megadrive.exe`, `retro-translator-mastersystem.exe`,
   `retro-translator-gamegear.exe`, `retro-translator-sg1000.exe`. They are the same program, always the same version.
2. Open it, pick a game, the language to translate into and the folder for the translated copy.

Download it only from this page: this repository is the only official source, and an executable from anywhere else is
not ours. From version 0.3.20 on, the program installs an update only when it carries our signature.

The exe is portable. The first time a game is opened, Retro Translator plays it by itself for a few minutes to learn
it; after that the game opens translated right away, and a translated copy of the same file type is saved for any
emulator. When a new version is published, the home screen offers it and updates in one click.

| Key | Button |
| --- | --- |
| Arrows | D-pad |
| Z / X / C | A / B / C |
| Enter | Start |
| F1 | Translation on/off |
| Esc | Quit |

## Languages

- Games in English, French, Spanish or Japanese (detected by itself).
- Translated into Portuguese (Brazil), Portuguese (Portugal), Spanish, English or French.

## Limitations

- Machine translation: most sentences read well, some come out literal or wrong.
- Graphic text (logos, title art) and games whose letters never appear on screen are translated only in part or not
  at all.
- Japanese: a kanji read wrong can change the meaning of a sentence.

## Problems and ideas

Open an [issue](https://github.com/LeoFeitosa/retro-translator/issues) with the game, the language and what you saw.
Security problems: see [SECURITY.md](SECURITY.md).

## License

Retro Translator is free for **noncommercial** use under the [PolyForm Strict License 1.0.0](LICENSE.md): you may
download it from this repository and use it for personal, hobby, study and research purposes. You may **not** sell
it, use it in a commercial product or service, redistribute it, or change it, take it apart or use any part of it in
another work. Its source code and the data it learned are not published. Copyright LeoFeitosa.

The program bundles third-party software, each under its own license: see [THIRD_PARTY.md](THIRD_PARTY.md). The
sources those licenses require travel inside the executable (`retro-translator.exe --third-party-sources`).
