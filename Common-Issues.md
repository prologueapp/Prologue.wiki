Table of Contents
=================

* [My book isn't showing up in Prologue](#my-book-isnt-showing-up-in-prologue)
* [Embedded chapters aren't working](#embedded-chapters-arent-working)
* [Playback position unexpectedly jumps when pausing](#playback-position-unexpectedly-jumps-when-pausing)
* [The app isn't translated into my language!](#the-app-isnt-translated-into-my-language)

### My book isn't showing up in Prologue

TODO

### Embedded chapters aren't working

TODO

(see [[Embedded Chapters|Metadata#embedded-chapters]])

**Suggested workaround for M4B:** Re-mux media file with FFmpeg (or another program):  
`ffmpeg -i <input file> -map 0:a -map 0:v -c copy <output file>`  
Note, that this will NOT retain sort-title and sort-album metadata, as described in [[Cover artwork/FFmpeg|Metadata#ffmpeg]].

### Playback position unexpectedly jumps when pausing

This is a [known issue](/prologueapp/Prologue/issues/1) with VBR MP3 files which is yet to be fixed.

**Suggested workaround:** Re-encode to a different format, preferably with CBR (see [[File Formats|File-Formats]])

### The app isn't translated into my language!

If you'd like to help, the translation project is [here](https://crowdin.com/project/prismprologue).