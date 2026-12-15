# Changelog

All notable changes to the audio clips plugin. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Security

- **serde_json 1.0.157** (RUSTSEC-2026-0649, RUSTSEC-2026-0650): a JSON value from untrusted input could overflow the stack, and a `RawValue` read from a map skipped validation.
- **serde 1.0.230**: the version we used (serde 1.0.229, with serde_core and serde_derive) was yanked from crates.io.

## [0.5.3] - 2026-12-07

### Added

- **The manifest names the manual** (mateusrdp/oxiguitar-ai#29): its new `manual` key gives the address of this plugin's manual, https://mateusrdp.github.io/oxiguitar-clips/, where OxiGuitar's AI assistant reads how to use the plugin. Older versions of OxiGuitar ignore the key. The SDK is at its tag, `v0.29.0` (plugin interface 3.3), whose manifest check knows the key; the plugin still asks for interface 3.0.

## [0.5.2] - 2026-11-30

### Changed

- **No descriptions in the clip window** (mateusrdp/oxiguitar#353): the lines under Path and Offset and the one about how the clip plays are gone; the manual explains them.

## [0.5.1] - 2026-11-29

### Changed

- **Dependencies**: `timestretch` 0.17.0, `rusty_flac` 0.5.2, `rusty_mp3` 1.2.2 and `opus-pure` 0.2.5, used exactly as published, and newer versions of the actions that build the documentation site (`checkout`, `upload-pages-artifact`, `deploy-pages`). Nothing changes in how clips behave.

## [0.5.0] - 2026-11-29

### Changed

- **Plugin interface 3.0** (mateusrdp/oxiguitar#358): the manifest asks for `"3.0"` and the SDK is at its tag, `v0.25.0`. Interface 3.0 keeps one version of every message and nothing for older plugins. A clip is the plugin's entry in the beat's `plugins`, where the score version 2 had an extension, and the effect reads the beats with clips from `prepare.beats`. It needs OxiGuitar 0.25 or later, which no longer loads plugins built for interface 2.

## [0.4.0] - 2026-11-29

### Changed

- **Plugin interface 2.0** (mateusrdp/oxiguitar#346): the manifest asks for `"2.0"` and the SDK is at the tag `v0.24.0`. Interface 2.0 is 1.16 without the plugin UI OxiGuitar drew itself; nothing else changes for this plugin. It needs OxiGuitar 0.24 or later, which no longer loads plugins built for interface 1.

## [0.3.0] - 2026-11-25

### Changed

- **The clip window is a Slint view** (mateusrdp/oxiguitar#346): `ui/clips.slint` draws it, with the same file, path, offset and Remove as before and its own OK and Cancel; the plugin no longer uses OxiGuitar's dialog tabs, which OxiGuitar 1.0 retires. Needs OxiGuitar 0.23.0 or later (interface 1.16).

## [0.2.0] - 2026-11-25

### Changed

- **The plugin file is a tar archive** (mateusrdp/oxiguitar#347): `build-oxp.sh` packs `manifest.json` first and the library second (`plugin.so`, `plugin.dll` or `plugin.dylib`), as OxiGuitar 0.23 and later read plugin files, which older OxiGuitars can't load. The SDK is at OxiGuitar v0.23.0 (interface 1.16). `scripts/test-all.py` 1.1.0, as in every repository.
- **CI outlasts a slow Ubuntu mirror**: it installs packages with `scripts/apt-install.sh`, the same file as in every OxiGuitar repository. apt is stopped only when its downloads have not grown for 2 minutes, then tried again on the next mirror; while they grow, it may take as long as it needs (24 Nov 2026: fixed 5-minute tries failed jobs on mirrors at 80 to 185 kB/s).

## [0.1.1] - 2026-11-24

### Added

- **An offset for each clip** (#8): the Audio Clip dialog's **Offset** field, under the path, starts the clip a little after its rest, or before it with a minus, to line up a recording without editing the file. Type seconds (`0.25`, `-1.5 s`) or milliseconds (`250 ms`) and press Enter; it is zero unless set, kept to the millisecond, at most an hour either way. A clip moved before the song's start is cut there. The line on the page still starts at the rest and ends where the sound does, and the red warning goes by where the clip sounds. Scores saved before keep their clips as they were.
- **Every test with one command** (mateusrdp/oxiguitar#273): `scripts/test-all.py` builds and runs all of this repository's tests, and tests the plugin against the newest OxiGuitar release, with a progress bar, a summary to paste into an issue and a log to diagnose from. The manual has a Features page naming the tests of every feature (CI checks it) and a Testing page.

### Changed

- **The manual explains the ideas behind the plugin** (its overview, with pictures), shows how to use it with screenshots, says in Architecture and strategy what it can't do yet, what is left out on purpose and where help is wanted, and has a Credits page listing every project it uses, with links and thanks. The README has a plain-words introduction and a Credits section.

## [0.1.0] - 2026-11-20

### Added

- **Audio clips** (mateusrdp/oxiguitar#240): the palette's **Clip** tool (Plugins section; also Plugins → Audio Clip…) gives the rest at the caret an audio file, chosen in the system's file dialog: WAV, FLAC, MP3 or Opus, the formats the audio export plugin writes. The file's path is kept relative to the score's folder (to move or share the folder whole) or absolute (the score can move, the file stays), as chosen in the dialog; the choice is remembered.
- **On the page**: a speaker and the file's name at the rest, then a line from there for as long as the clip lasts, across beats, bars and systems, with the score's tempo changes, ending in a hook. Clicking it opens the dialog. A clip that runs into the next clip of its track, or past a jump in the playing order (a repeat, an ending, a D.C.), is laid in red; it plays anyway.
- **Played along**: through its track's volume, pan, mute and solo, after the track's instrument and effects; from wherever playing starts, through loops and seeks; in audio exports too. At a practice speed other than 100 % the clip keeps its pitch (timestretch). A clip whose file is missing or unreadable is named in the footer, and its track plays without it.
