> [!NOTE]
> Some settings found in the Options dialog can be found in the other places in menu and shown as a separate window.

## Tape options

<img width="578" height="438" alt="slika" src="https://github.com/user-attachments/assets/4ac0ca51-c9b8-480e-a798-6c39a3ded09e" />

* Loading
    * On insert tape, auto show tape player
    * Fast Load

* Saving
    * CSW compression method -- The CSW specification defines two compression possibilities:
        * The simple RLE compression
        * Z-RLE (RLE compression, further compressed using zlib algorithm)

## Snapshot options

<img width="502" height="407" alt="slika" src="https://github.com/user-attachments/assets/ebe358b6-6d87-443e-9e16-c9a7f93aeaac" />

* Loading szx snapshots
    * Skip joystick information (ignore the joystick saved in the szx snapshot files)
    * Skip cassette information (do not try to load tape files saved in the szx snapshot files)

* Saving szx snapshots
    * Cassete info -- if a tape file is currently open in Swan, it can be saved in szx snapshot - it can be embedded in the snapshot (then it can be compressed with zlip algorithm or not) or just the path on current filesystem can be stored.
    * Do not compress ram and rom blocks -- the szx specification allows these to be compressed or not, check to skip compression

## Auto saving in-memory snapshots

<img width="564" height="547" alt="slika" src="https://github.com/user-attachments/assets/c94a656a-da6a-4aef-a068-463721997373" />

These options are explained in the [Autosaving snapshots](Autosaving-snapshots), where they can also be set.

## Spectrum colour palette

See: [Colour palette editor](Colour-palettes)

## Joystick options

See: [Joystick editor](Joystick-editor)

## Key mappings

See: [Key mappings](Key-mappings)

## Spectrum model

<img width="564" height="547" alt="slika" src="https://github.com/user-attachments/assets/66df683e-6b96-4843-ac14-2a35ca4a8ac0" />


Swan currently supports
- Spectrum 16K
- Spectrum 48K
- Spectrum 128K (Sinclair)
- Spectrum +2 (Amstrad)

Spectrum +3 is not yet supported

**Keyboard model** - when model 16K or 48K is chosen, you can choose between issue 2 keyboard (found on early Spectrums) and issue 3 keyboard emulation.

**ULA timings** - [early or late](https://github.com/redcode/ZXSpectrum/wiki/Late-timings)

**Custom roms** - for 16K or 48K model, a 16K file must be selected; for 128K, you can choose either one 32K file or two 16K files.

## Sound options

<img width="545" height="513" alt="slika" src="https://github.com/user-attachments/assets/925b0069-738b-4ac3-9758-1633615cd51e" />

**Path to portaudio library** -- to play sound, the portaudio library is used. Swan has to be able to find it. If it is not in system path (or, in Windows, in same directory where Swan executable is), here you have to store the full path to portaudio library.
- On Windows, the portaudio dll can be [downloaded from here](https://github.com/spatialaudio/portaudio-binaries) -- you need the dll of the same bitness as the Swan executable.
- On Linux, you can install portaudio from your distro's repository.

**AY sound output mode** -- AY sound chips had three output channels, named A, B and C -- Spectrum computers normally had mono output, all three channels are directed to one output. Anyway, the channels can be directed to stereo output (as they were on other computers and Spectrum clones) in either A-B-C or A-C-B form -- the channel A goes to the left stereo channel, either C or B to the right channel and the middle AY channel is divided between left and right stereo channel.

## Toolbar

See: [Toolbar customisation](Toolbar-customisation)