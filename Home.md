Welcome to the MusicDefinitionLanguage wiki!

# What?
Music Definition Language is a half-baked idea for a language that defines how to re-create music, in plain text.

# Why?
## Musicians
Musicians would benefit greatly from having tools similar to programmers. These abilities would be extremely useful:
* Diff versions of songs for changes.
* Search the plain-text structure of songs for information.
* Analyze the plain-text version of songs for research.

## Audiences
If music can be defined in plain-text, then the time required to download a music file depends on the size of the plain-text file. The author assumes that this will be smaller than the size of current music files.
* Smaller audio files. This has several benefits:
	* Decreased network bandwidth required to download audio and video.
	* Decreased storage requirements for music on computers.
* Massive flexibility in playback.
	* Adjustable tempo.
	* Adjustable pitch.
	* Add/remove instruments as you please.
* The ability to gain meta-data about any song in MDL. How many bars are in the song? How many instruments? What notes are used?

# How?
The idea so far: MIDI for musical events + synthesizers for instruments + a file dictating when those events occur, on which instruments.

First: Define a schema for how music should be represented.
Second: Write a parser that converts MDL (Music Definition Language) programs into an abstract representation of a song.
Third: Write programs that take that abstract representation, and feed it through software to play back a song.