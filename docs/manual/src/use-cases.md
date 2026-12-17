# How to use it

## Add a clip

1. Put the caret on a rest, in the track the clip should play through. A clip plays through its track's volume, pan, mute and solo.
2. Click **Clip** in the palette's **Plugins** section:

![The end of the palette: the Notation section, then the Plugins section with its Clip tool](images/clip-palette.png)

3. Choose a WAV, FLAC, MP3 or Opus file in the system's file dialog, and whether to keep its path **relative to the score** or **absolute**. Relative: move or share the score's folder with the score and its `.oxg` file, and the clip comes along. Absolute: the score can move, and the file stays where it is.
4. The page shows a speaker and the file's name at the rest, and a line to the beat where the clip ends:

![A clip on a rest: a speaker and the file's name at the rest, and a line running across the next system to where the clip ends](images/page.png)

Click the clip on the page to change or remove it.

## Line it up

If the recording doesn't start right on the beat, give the clip an **Offset** in its dialog instead of editing the file. Type how much later than the rest it should start, like `0.25` or `250 ms`, or how much earlier with a minus, like `-1.5`, and press Enter. The line on the page then ends where the sound does. A clip that starts before the song does is cut there.

## What you can do with it

- Put a clip on a rest. Choose a WAV, FLAC, MP3 or Opus file in the system's file dialog. Click a clip on the page to change or remove it.
- See it. The page shows a speaker and the file's name at the rest, then a line to the beat where the clip ends, across bars and systems.
- Hear it with the track. A clip plays through its track's volume, pan, mute and solo, from wherever playing starts, and through loops. It also goes into audio exports. At a practice speed other than 100 %, it keeps its pitch.
- Line it up. Start a clip a little after its rest, or before it, with its **Offset**, in seconds or milliseconds.
- Keep a clip with the score. Choose a path **relative to the score** to move or share a folder with the score, its `.oxg` file and the clips together. Choose **absolute** to keep clips where you work on them.

A clip that runs into the next clip of its track, or past a repeat or a D.C., is drawn in red. It still plays.

A missing file is named in the footer when the song is played or exported, and the track plays without it.
