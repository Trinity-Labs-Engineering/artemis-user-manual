# Manual changelog

## Houston Armstrong 1.1 · 26 November 2026

Changes since the Artemis 1.0 user manual. This edition covers the device running Houston Armstrong 1.1 and Launchpad 1.0.

### Getting started and navigating

- Replaced the 1.0 screen walkthroughs with captures from the current Artemis touchscreen. The [manual](README.md) now opens with a clean-sound check, wiring guide and links to five task-based chapters.
- Updated startup for a unit that opens directly in Houston. The tile-based Home screen has separate **Create** and **Library** actions for presets, songs and setlists, plus **My Pedalboard**, **Tone Library** and **Capture**. The music-note button returns to Jam.
- Documented the short-press **tl** menu, its brightness control, swipeable setlist shortcut, return to Launchpad and confirmed power actions. Added hands-free navigation on Home and in the libraries, plus the clean-start procedure for the collapsed audio-mute notice.
- Updated My Pedalboard for the first-use welcome screen, compact loop tiles, pedal library, numbered board configurations and the MIDI device/channel strip.

### Building and editing sounds

- Updated the Full routing editor and added the **Looper** template alongside **Full** and **Virtual Only**. Covered the two-chain Virtual Only layout and how to convert an existing preset for stereo looping. [Building a preset](BUILDING.md)
- Reworked the routing instructions for the current Bus B controls, output swapping, separate or paired L6/L7 loops, and Pre/Mid/Post placement. Added virtual split cables, pre- and post-effect taps, and the receiving loop’s **Normal/Split** input blend.
- Documented virtual-loop previews, editing an effect from a preview, soloing a loop, bypassing the pedal group while keeping the amp and cab active, and editor undo/redo. Updated the mixer, relay CTRL and input-buffer instructions. Added the per-loop processing-load display and the CPU temperature warnings at 70 °C and 80 °C.
- Updated preset recall and level guidance for the revised switching path, modelled amp gain and imported IR levels. Compare an older sound with its neighbours at rehearsal volume after updating.
- Covered the new focus views for pedals, amps and cabinets, including model artwork, zoom where available, and moving between effects. **EXP** and **MOD** support assignment ranges and group bypass. One expression pedal can control several parameters.
- Added automatic parameter movement with **LFO**, **Envelope**, **Pitch tracker** and **Random** sources. Updated delay time in milliseconds, manual/tap tempo and MIDI clock subdivisions.

### Effects, amps and captures

- Updated the catalogue to match the names and models offered in the drawer. New or expanded groups include **Studio Compressor**, **FET 76** and **Opto Leveler**. Drive additions include Klon Centaur, Flapjack, Yen Drive, OCD Drive and Mouse Drive. Fuzz additions include Big Muff Pi, Bias Fuzz, Fuzz Machine, the four Muff Laboratory stages and both Harmonic Percolator variants. [Effects reference](EFFECTS.md)
- Updated renamed effects, including **Trinity Screamer → Tube Screamer**, **TLA800 Preamp → JCM800 Preamp** and **TLA95 → GCB 95**. **Cover-D**, **CST-BT1**, **Distortion MK2**, **Thick Distortion**, **Baxandall** and the standalone **Low/High Pass Filter** are absent from the current drawer. For adjustable cuts, use Artemis EQ.
- Added **Virtual Capo**, guitar/bass pitch tracking, **Phase 90**, **Harmonic Tremolo**, and the **Spring Reverb**, **Dattorro Plate**, **Zita Hall** and **JP Ambient** reverbs.
- Added the compressor graph and the **Artemis EQ** band editor with up to 16 bands, adjustable Q, shelves and cuts. Documented how older graphic and parametric EQ presets open in the new editor.
- Listed the 16 modelled heads and their controls, including the **Meridian Lead**, **Rectified Red** and **Caliber Lead** high-gain models, plus the 11 built-in cabinets and imported IR controls. Added guidance for checking the levels of older amp presets.
- Expanded NAM setup to cover collections and variants, automatic grouping of imported files by name, dual amp captures, **A/B Mix** and **Delta Delay**. Updated USB import and amp/pedal classification.
- Added Houston’s **Tone Library** and integrated **TONE3000** browser, including account linking, search, downloads, auditioning in a signal chain, and finding presets that use a file.
- Added **Capture** for a physical pedal or chain, from setting sweep and return levels through private-pack training, checking progress and downloading the finished NAM. [Capture your own pedal](EFFECTS.md#capture-your-own-pedal)

### Songs, setlists and live control

- Updated Jam, Invert, Stompbox Mode and the tuner. Added the built-in Jam Help practice layout, slot copying and per-slot **Activate on Press**, **Activate on Release** and **Momentary** operation. [Playing live](PERFORMANCE.md)
- Documented trying a standalone preset against a song, making it the sound of a slot, selecting default sounds and assigning utilities including **Stompbox Mode** and **Global Mute**.
- Added song BPM and the optional song-wide master input/output settings for a stage rig. Master routing starts bypassed so a song can retain each preset’s own routing.
- Expanded looper coverage to the eight-track recorder, looper-ready preset switching, Pre FX and Post FX recording, overdubs, playback count-in, waveform trimming, backing-track import and WAV export. Documented when switch 3 clears the selected track.
- Updated setlist creation, including selecting songs in playing order from the Songs library, reordering rows and setting the starting sound for each song in a setlist.

### Settings and MIDI

- Replaced the separate footswitch and LED pages with **Footswitches and LEDs**. Documented the switch’s Press and Invert assignments, the one-second hold on release-mode slots, LED behaviour, and where to calibrate hardware colours. [Settings and MIDI](SETTINGS.md)
- Updated screen brightness and tuner preferences, colour and tag controls, and expression setup with live **In/Out**, output limits, smoothing and curves.
- Updated MIDI device linking and favourites, named/custom device functions, ordered Send rows, per-slot MIDI utilities, and the combined receive/send clock page.
- Replaced the old implementation table with the current live map. Recorder, slot editing and bypass actions use **PC 16–40**. Bluetooth mapping and connection messages use **PC 41–43**. Added guidance for players updating an existing controller.
- Added Houston’s Wi-Fi, USB transfer, update and System controls, including storage usage, archives and the consequences of each reset option.

### Launchpad, transfers and maintenance

- Replaced the tab-based directions with the **Apps**, **Files** and **System** groups and their top-bar shortcuts. Documented apps, websites, package installation, VNC screen sharing and footswitch navigation. [Launchpad](LAUNCHPAD.md)
- Updated Wi-Fi for hidden networks and venue web sign-in, and documented optional Bluetooth MIDI pairing and map synchronisation.
- Reworked the NAM and IR library walkthroughs for the Files screen, TONE3000 website downloads and the guided USB handoff to Houston. Added Tracks and Recordings, including how to copy a multitrack session with its timing intact.
- Updated Wi-Fi and USB update paths, including space checks, saved bundles, installation, restart and the matching firmware step when required.
- Expanded backup and recovery to cover the Archive Library, **Restore** and **Merge**, compatibility checks and **Flatten** for older routes. Distinguished **Reset Houston data** from **Full factory reset**, which also erases recordings, on-device backups and connection settings.
- Added the development Terminal, AppMan, optional Files browser and the recovery tools, including crash reports and selecting the previous system for the next restart.
- Added shared **32/64-frame** audio buffer settings, network and hardware status, LED calibration and saved colour configurations, plus troubleshooting for imports, startup and updates.
