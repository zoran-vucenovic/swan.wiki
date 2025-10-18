The main menu, shown on the top of the Swan main window, contains all actions and emulator settings.

# File

<img width="428" height="231" alt="File" src="https://github.com/user-attachments/assets/7bc06eeb-081e-4d8f-b310-7b8c796ead32" />

### Open

This menu entry opens a tape or snapshot file.

The supported tape formats are: [tzx](https://worldofspectrum.net/TZXformat.html), [tap](https://sinclair.wiki.zxnet.co.uk/wiki/TAP_format), [pzx](http://zxds.raxoft.cz/pzx.html), [csw](https://web.archive.org/web/20220220082010/http://ramsoft.bbk.org.omegahg.com/csw.html)

The supported snapshot formats: [szx](https://www.spectaculator.com/docs/svn/zx-state/intro.shtml), [sna](https://worldofspectrum.org/faq/reference/formats.htm#SNA), [z80](https://worldofspectrum.org/faq/reference/z80format.htm)

Files (tapes and snapshots) can be packed in zip files; Swan will unpack the file from zip into memory and load it. If a zip file contains more than one file with recognised extensions (tape or snapshot), the list of these files will be offered to user, to choose a file entry from the zip archive.

### Save

Saving snapshot -- there are three Menu items for saving snapshot in the three supported snapshot file formats.

### Load binary file

The binary file is directly loaded into the RAM memory (inside the mounted RAM area). The user is asked for the RAM start address where the binary is placed.

### Recent files

Choose from the list to quickly open a recent file:

<img width="706" height="623" alt="slika" src="https://github.com/user-attachments/assets/117c833f-8b58-431b-9334-e82f4c9e4aab" />

# Emulation

<img width="423" height="215" alt="Emulation" src="https://github.com/user-attachments/assets/6306e29c-5fdb-417c-95d4-2ccc018f31c4" />

### Pause

Pause emulation

### Reset Spectrum

Reset the computer -- the "hard" reset, as if the Spectrum is turned off and on.

### Signal processor

<img width="433" height="261" alt="slika" src="https://github.com/user-attachments/assets/541a3b58-9398-4455-8e55-cfcf494dc866" />

* NMI -- the processor non-maskable interrupt pin. Most of the times it is like resetting the computer.
* Reset CPU -- the processor "reset" pin -- the difference from [Reset Spectrum](#Reset-Spectrum) menu entry is that here only the processor is reset. You could hardly experience the difference, though.

### Decrease speed, Increase speed, Normal speed, Full speed

Control the emulation speed

# Options

<img width="375" height="450" alt="Options" src="https://github.com/user-attachments/assets/fa21a2ed-4d2f-40e5-bfeb-1eeb67799c0f" />

### Increase size, Decrease size

The original size of Spectrum display looks small on modern computer resolutions. So, you would probably want to increase the size.\
Use `Page Up` and `Page Down` keys to increase or decrease the screen size.

### On-screen keyboard

If you don't remember where the commands on Spectrum keyboard are located, or if you simply prefer using mouse to keyboard, the on-screen keyboard will help. When a shift key (Caps or Symbol shift) is clicked, it remains down until another key is clicked.

<img width="841" height="354" alt="slika" src="https://github.com/user-attachments/assets/e0673629-a8da-4589-bb21-12ef2d1be7bf" />

### Key mappings

Opens the [Key mappings editor](Key-mappings).

### Colour palette

Opens the [Colour palette editor](Colour-palettes).

### Mute sound

### Portaudio library path

The user is offered the dialog to enter the path to portaudio library file.\
The emulator uses the portaudio library to play sound. To be able to play sound, Swan needs to know where to locate the library file (.dll on Windows, or .so on Linux).\
If the library file is located in the system path (or, on Windows, in the application directory), Swan should be able to locate it automatically and **this path should be left empty**.

* On Windows, the portaudio dll can be [downloaded from here](https://github.com/spatialaudio/portaudio-binaries) -- you need the dll of the same bitness as the Swan executable.
* On Linux, you can install portaudio from your distro's repository.

### Model

Choose a Spectrum (and keyboard) model. Currently supported models are:
* Spectrum 16K
* Spectrum 48K
* Spectrum 128K
* Spectrum +2

When 16K or 48K model is chosen, you can also choose the keyboard model (keyboard issue 2 or issue 3)
See also: [Spectrum model in Options dialog](Options-dialog#spectrum-model)

### Late timings

Choose between [early or late ULA timings](https://github.com/redcode/ZXSpectrum/wiki/Late-timings).

### Joystick

Opens the [Joystick editor](Joystick-editor).

### Joystick enabled

Enable or disable the chosen joystick. See also [Joystick editor](Joystick-editor).

### Fast tape loading

Swan speeds up tape loading. Currently this is what Swan does:
* if the tape uses the standard ROM loading routine, Swan intercepts [LD_EDGE_1 routine](https://skoolkid.github.io/rom/asm/05E3.html#05E7)
* not every frame is drawn on the screen (screen drawing takes a lot of time, so skipping frames helps achieving speed. This is the only situation in which Swan doesn't draw every frame).
* Full possible speed is on (no waiting between frames).

### Autosaving snapshots

See [Autosaving snapshots](Autosaving-snapshots)

### Autosaving snapshots enabled

Enables or disables the snapshots autosaving

### Toolbar

Opens the [Toolbar editor](Toolbar-customisation).

### Show toolbar

Show or hide the toolbar.

### All options

Opens the [All options dialog](Options-dialog).

# Tape

<img width="404" height="301" alt="Tape" src="https://github.com/user-attachments/assets/7ea92696-9a52-4a73-9dcb-1ac10d5835b6" />

### Show Tape player

Shows [the tape player](Tape-player)

### Insert tape

Load a tape file (the supported tape formats are [tzx](https://worldofspectrum.net/TZXformat.html), [tap](https://sinclair.wiki.zxnet.co.uk/wiki/TAP_format), [pzx](http://zxds.raxoft.cz/pzx.html), [csw](https://web.archive.org/web/20220220082010/http://ramsoft.bbk.org.omegahg.com/csw.html)).

Unlike [File->Open](#open) menu entry, here the snapshot files are ignored, only tape file formats are loaded. Also, if you choose a zip file, Swan will search for tape files only inside the zip.

### Eject

The tape is removed from the player (if it was loaded).

### Play

Start the tape (if a tape is loaded and not playing).

### Stop

Stop the tape (if playing).

### Rewind, Previous block, Next block

Move through the tape blocks.

### Start tape recording (csw), Stop tape recording

You can save Spectrum output to a csw file.\
For example, if you have a programme typed in the emulated Spectrum, and type `SAVE "Something"`, choose "Start tape recording" in the menu and press enter inside Spectrum to start the output. After the Spectrum finishes the saving routine, choose "Stop tape recording". Then the Save dialog will pop up, asking you for a file path and name, and the csw file will be saved. This csw file can be then loaded in the Tape player.

# Debug

<img width="359" height="103" alt="Debug" src="https://github.com/user-attachments/assets/68ecc916-17e0-488e-ac0c-7a8413b78b79" />

### Debugger

Opens the Debugger window. _(To be written...)_

### Pokes

In many games you can cheat by "poking" the memory.\
In [The Tipshop](https://www.the-tipshop.co.uk/cgi-bin/info.pl?name=Solomon%27s%20Key) website you can find the pokes for the game you need.\
For example, in [the tipshop entry for Solomons Key](https://www.the-tipshop.co.uk/cgi-bin/info.pl?name=Solomon%27s%20Key) you can find:

> Infinite Lives 49344,0  
> Infinite Fireballs 50831,0  
> Immunity 49334,201  
> Infinite time 37995,0  

Let's say that we want Immunity and Infinite time.  
Then, after loading the game, we can enter these in the _Input pokes_ editor:

<img width="361" height="409" alt="slika" src="https://github.com/user-attachments/assets/c2a35a04-a7e9-4334-90df-bfbb9aa71c6e" />

# Help

<img width="424" height="112" alt="slika" src="https://github.com/user-attachments/assets/53832436-2fd1-43af-90b9-94b1598a55ee" />

