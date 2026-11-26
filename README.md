# Artemis User Manual

**Houston Armstrong 1.1 · Launchpad 1.0**

<a id="introduction"></a>

Artemis lets you put a drive pedal, a built-in delay and a modelled amp in one signal chain, then recall the whole sound with a footswitch. **Houston** is where you build and play those sounds. **Launchpad** manages the device, its files and its other apps.

If you're setting up for the first time, start with [Quick start](#quick-start). If you already have a board full of sounds, see [what has changed](CHANGELOG.md). The screenshots show a working Artemis. The names, colours and files you see will depend on what you have saved.

<a id="table-of-contents"></a>

## Find your way around

| What would you like to do? | Where to go |
| --- | --- |
| Plug in an instrument, amplifier, stereo pedal or expression pedal | [Quick start](#quick-start) · [Connections](#connections) |
| Open a library, get back to the sound you're playing or close Houston | [Houston Home](#houston-home) |
| <a id="my-pedalboard"></a><a id="building-a-preset"></a><a id="routing-basics"></a>Set up a pedalboard, change the order of your pedals or build a preset | [My Pedalboard and the Preset Editor](BUILDING.md) |
| <a id="digital-effects"></a>Find a digital pedal, choose an amp or cab, use a NAM or make a capture | [Digital Effects and Tone Library](EFFECTS.md) |
| <a id="playing-live"></a>Create a song, arrange a setlist, use the looper or play in Stompbox Mode | [Playing live](PERFORMANCE.md) |
| <a id="common-settings-and-preferences"></a><a id="midi"></a><a id="midi-implementation"></a>Change footswitches, colours and expression response, or control a MIDI pedal | [Settings and MIDI](SETTINGS.md) |
| <a id="launchpad-basics"></a><a id="artemis-software-updates"></a>Connect Wi-Fi, open another app, move files, update Artemis or restore a backup | [Launchpad](LAUNCHPAD.md) |
| Track down a problem or check hardware details | [Troubleshooting](#troubleshooting) · [Specifications](#specifications) · [Glossary](#glossary) |

## Quick start

### Connect an instrument and hear it through Artemis

1. Turn your amplifier down. Connect your instrument to **IN A** and **OUT L** to the amplifier's instrument input with ordinary ¼-inch instrument cables. Houston calls IN A **input 1**.
2. Connect the supplied **12 V DC, 2 A, centre-positive** adapter and switch on Artemis. Houston normally opens at startup. If you're in Launchpad, tap the **TL** logo, or choose **Apps → Apps → Houston → Ready To Launch**.
3. If you see **Make Artemis Yours**, tap **Open My Pedalboard**. Here you can name pedals, assign them to the loops you're using and link MIDI devices. You can start with an empty board and add pedals later. [Set up My Pedalboard](BUILDING.md)
4. In Houston, tap the **house** in the navigation bar. Under **Presets**, tap **Create**, then choose **Full**. This opens the routing page. Check that **IN PATH A** reads **1**. For Bus B choose the leftmost routing symbol at the bottom, the one with a single straight yellow line. With just Path A, both outputs read **MIX**.
5. For a first check, leave the effect positions empty and any unconnected physical loops bypassed. Tap the blue sliders at the top right to open the mixer. Check that **Bus A** is up and that mute is off, then return to the editor.
6. Tap the pencil beside **New Preset** and name it *First Clean*. Leave the editor and choose **Save** when prompted. Open **Home → Presets → Library** and tap the name on its card. Selecting a preset enables the audio path if Houston started muted. Play a few notes and slowly raise the amplifier volume. You now have a clean sound to compare with as you add effects.

![A new Full preset with input 1, one yellow signal path, five empty pedal positions and MIX at both outputs](assets/screenshots/current/preset-full-empty.png)

An orange speaker icon in the bottom-right corner can show that Houston started with the audio muted. Tap the icon to read the message, or tap again to collapse it. Recall your saved preset to begin playing.

### Add one pedal

Turn the amplifier down. Run **L1 SND → pedal input** and **pedal output → L1 RTN**. Power the pedal and switch its effect on. In **My Pedalboard**, assign the pedal to **L1** so Houston knows what is plugged in.

Open your preset for editing. Place the pedal from the drawer into the first position on Path A. Bring the amplifier back up, then double-tap the pedal in the route to hear it in and out. The cable stays in L1 even if you move the pedal further along the chain. Save once you're happy with the sound. [Build and edit a preset](BUILDING.md)

### Take that sound into a song

A **preset** is a sound. A **song** gives you five footswitch slots for sounds or actions. A **setlist** puts songs in playing order. You can reuse the same preset in several songs.

Open **Home → Songs → Create**. Add your saved preset to a slot, give the song a name and save. Add another sound or a utility such as the tuner when you're ready. The Jam Page is where you play this layout with the five switches. [Songs, utilities and setlists](PERFORMANCE.md)

### Shut down

Save open edits and turn down the amplifier. Briefly press and release the physical **tl** power button to open the Home pop-up, tap **Shut Down** and confirm. Allow shutdown to finish before disconnecting the supply. The physical shutdown shortcut is a three-second hold.

<a id="houston"></a>
<a id="houston-home-screen"></a>

## Houston Home

The **house** in Houston's top bar opens the library Home screen. Tap the Wi-Fi symbol at the top right to connect to a network, or the gear to open Settings. **Presets**, **Songs** and **Setlists** each offer **Create** and **Library**. **My Pedalboard** describes your physical wiring, **Tone Library** helps you manage NAM captures, cabinet IRs and recordings, and **Capture** walks you through capturing a rig. Tap the music note to return to Jam.

![Houston Home with Create and Library shortcuts and tiles for My Pedalboard, Tone Library and Capture](assets/screenshots/current/houston-home.png)

A short press of the **tl** power button opens a second Home menu over the screen you're using. Adjust brightness at the top, open a shortcut, or swipe the **Open a Setlist** tile sideways to choose a saved setlist. Use **Open a Song** when you want the song library in one step. The bottom row takes you back to Launchpad, restarts Artemis or shuts it down. Press **tl** again, tap **×** or tap a footswitch to dismiss the menu. The footswitch used to dismiss it is consumed, so your sound stays selected.

![The physical power button's Home menu with shortcuts, brightness and power controls](assets/screenshots/current/home-popup.png)

### Navigate with your feet

On Houston Home, switches **1** and **2** move the highlight up and down. **3** and **5** move left and right, and **4** opens the highlighted tile or action. Try moving to **Presets → Library**. Inside the preset library, **3** and **5** move between cards, **4** loads the highlighted sound, **1** edits it and **2** duplicates it.

In an editor, selecting an adjustable control can change what the switches do. In the mixer, move the highlight to a fader and press **4** to select it for adjustment. Press **1** to raise the level or **2** to lower it. Back on Jam, the switches return to the sounds and utilities in your song. [Playing live](PERFORMANCE.md)

## Connections

![Rear panel of Artemis showing inputs, sends and returns, EXP, CTRL, outputs, DC power, USB-C and MIDI](assets/images/artemis-io.JPG)

| Rear-panel marking | What plugs in here |
| --- | --- |
| **IN A / IN B** | Two independent unbalanced ¼-inch TS inputs. In Houston, these are input **1** and input **2**. A bus is the signal path you assign to an input. |
| **L1–L5 SND / RTN** | For each mono pedal, use SND to feed its input and RTN to receive its output. L1–L3 can move between the two buses. L4–L5 stay on Bus A. |
| **L6/7 SND L / SND R / RTN L / RTN R** | Two fixed end-of-chain loops. For one stereo pedal, connect both sends to its matching inputs and both outputs back to the matching returns. My Pedalboard can also show L6 and L7 as separate mono pedals. |
| **EXP 1 / EXP 2** | Connect a compatible expression pedal with a ¼-inch TRS cable. Enable the input, check its travel, then assign it to a control. [Expression setup](SETTINGS.md) |
| **CTRL 1 / CTRL 2** | Isolated relay contacts on ¼-inch TS sockets for a compatible amplifier channel or footswitch input. Check the amplifier's footswitch wiring before connecting. Save the required states with your preset. |
| **OUT L / OUT R** | Main unbalanced ¼-inch TS outputs to your amp, or to left and right inputs on a stereo rig. For a single amp, start with OUT L. |
| **12 V DC** | Supplied centre-positive DC adapter, 2.1 mm barrel. Keep this connected when using USB. |
| **USB** | USB-C device port. Connect a computer with a data-capable cable to transfer files. |
| **MIDI IN / OUT** | Five-pin DIN. Connect controller OUT to Artemis IN, and Artemis OUT to the receiving pedal's IN. The pedal still needs its audio cables. [MIDI routing and messages](SETTINGS.md) |

### Two useful rigs

**One instrument, two sounds.** Plug the instrument into IN A. A Full preset can feed input 1 to both buses. Use a dry Bus B to blend clean signal with effects, or choose Effects to build a second chain. Listen to each path separately before balancing them in the mixer.

**Stereo in and out.** Plug the left source into IN A and right into IN B. Choose Effects on Bus B, assign inputs 1 and 2 to A and B, then select separate output sources. Connect OUT L and OUT R to the matching destinations. If both outputs say MIX, each carries the combined buses. [Routing and output choices](BUILDING.md)

![Example pedalboard with physical pedals connected to Artemis](assets/images/physical_setup.jpg)

### USB file transfer

Start the relevant transfer in Launchpad. The computer mounts an **ARTEMIS** drive. Copy the files into the folder for that task, wait for copying to finish, eject the drive on the computer, then finish the transfer on Artemis. Both steps matter because Artemis needs control of the drive to import files and launch apps. [File types, folders and transfer walkthroughs](LAUNCHPAD.md)

<a id="maintenance-and-troubleshooting"></a>

## Troubleshooting

Start with a low listening level and a preset you know. Change one thing at a time so you can hear which stage makes the difference.

| What you notice | What to check |
| --- | --- |
| No sound at the amplifier | Test the instrument cable into the amp. Reconnect to IN A and OUT L. Choose input 1 on A, Bus B Off and bypass unconnected loops. Check global mute, Bus A mute and level. If a pedal only goes silent when its loop is on, check its power and both patch cables. |
| One side of a stereo rig is silent | Check both main cables and the left/right sends and returns. Check the fixed-loop setup and both output selectors. Try bypassing L6/L7 to isolate the stereo pedal. In a song, also check its master input/output settings. |
| A sound clips or jumps in volume | Compare with the clean route. Check the level going into the first stage that clips, especially a capture or amp. In the mixer, check virtual-loop input/master and bus levels, including any expression assignment that changes them while you play. |
| Two paths together sound thin | Listen to each bus alone, then compare Bus B polarity while they are mixed. Digital processing can also delay one path relative to the other. |
| Hum appears when a pedal is added | Try the short instrument–Artemis–amp route. Reconnect one pedal and supply at a time, and check the send and return cables. Keep protective mains earths connected. |
| A switch selects the wrong sound or only works on release | Check the song slot's press/release mode, its hold action, the Invert Menu and Stompbox Mode. In the looper the footswitches have their own labels. [Playing live](PERFORMANCE.md) |
| A preset in a song or library is greyed out | While the looper is open or playing, only looper-ready presets can be selected. Stop playback and close the looper, or choose a looper-ready preset. |
| An expression pedal moves on screen but the effect doesn't change | Check the assigned source, the active preset, the target parameter and its range. If the input meter stays still, check the TRS cable, selected input and its live **In** reading first. [Settings and MIDI](SETTINGS.md) |
| The controller calls up the wrong song or pedal | Match MIDI channels and use the current **MIDI Map & Help** for library addresses. Check whether your controller displays program numbers starting at 0 or 1. |
| A NAM or cabinet IR is missing | Finish the transfer, check the file in the appropriate library and reselect it in the amp, pedal or cab. If you removed a file used in a saved preset, import it again or choose a replacement and save. [Digital effects and files](EFFECTS.md) |
| A change disappears on recall | Save the preset for signal-chain edits and the song for slot changes. If several songs use the same library preset, editing the shared preset can change them all. Make a copy for a song-specific variation. |
| An update stalls or a USB drive doesn't appear | Keep DC power connected. Follow the step shown on Artemis. Check the data cable, transfer ownership and available space. Record any error and the bundle name before retrying. [Updates and recovery](LAUNCHPAD.md) |

### Getting support

Include your Artemis hardware revision, software version and build, the wiring, and the preset or song involved. Describe what you did, what you expected to hear or see, and what actually happened. A photo of the connections, a screenshot of the error, or the name of an update bundle can help support reproduce the problem. You can find the installed versions in **Houston → Settings → System → About**. [Email Trinity Labs](mailto:contact@trinity-labs.co.uk) · [Open a support ticket](https://trinity-labs.co.uk/support)

<a id="reference"></a>

## Specifications

| Item | Specification |
| --- | --- |
| Enclosure | Approx. 25.5 × 14.5 × 5.5 cm (10.0 × 5.7 × 2.2 in), 1.4 kg (3 lb). 2.5 mm bead-blasted, anodised aluminium with 5 mm solid walnut sides. |
| Power | 12 V DC, 2 A, centre-positive, 2.1 mm barrel. |
| Processor and controls | Raspberry Pi Compute Module 5, 2.4 GHz quad-core Arm Cortex-A76. 6.25-inch touchscreen, five momentary footswitches, five individually addressable RGB LEDs and one power button. |
| Analogue routing | Two independent inputs, two buses, five reorderable mono loops, two fixed loop channels, two outputs and a two-channel analogue mixer. Relay-switched true bypass on physical loops. |
| Buffers, pads and polarity | Shared input-buffer bypass. Selectable nominal −6 dB pads on the bus outputs before the mixer. Selectable polarity inversion on Bus B. |
| Digital processing | 48 kHz, 32-bit digital audio. V1 and V2 each insert at Pre, Mid or Post on either bus. Digital processing adds latency. Preset transition time depends on the route and models. |
| Control connections | Two TRS expression inputs, two isolated TS relay outputs, five-pin MIDI IN (optically isolated) and OUT, USB-C device port. |

![Artemis analogue architecture with dual inputs, loop order, virtual insertion points and output mixer](assets/images/analog-architecture.png)

**Pre** is before the first reordered loop. **Mid** is after slot 2 on Bus A or after slot 1 on Bus B. **Post** is after the last slot on that bus, before the final output routing. A bypassed loop still occupies its place. [Working with physical and virtual loops](BUILDING.md)

## Glossary

| Term | What it means on Artemis |
| --- | --- |
| Loop, send, return | A loop inserts an external effect. The send feeds the pedal and the return brings its output back. |
| Bus / path | One signal route through the unit. Parallel buses let you mix two routes or send them to separate outputs. |
| Slot | A position on the current page, such as a place for a pedal or one of five positions in a song. |
| Virtual loop / block | One of the two digital chains, V1 and V2, that you can place in the analogue route. |
| Bypass | Skip a pedal, loop or block while the signal continues. |
| Dry / wet | The unprocessed signal and the effected signal. |
| Preset / song / setlist | A saved sound, a five-slot performance layout, and an ordered list of songs. |
| NAM | Neural Amp Modeler. A capture file models the response of a particular rig or pedal. |
| IR | Impulse response. In a cab stage, it can reproduce the sound of a speaker and microphone combination. |
| Input gain / output level | Input gain sets how hard the signal drives a stage. Output level balances its volume against the bypassed signal or the next preset. |
| Mix / feedback | Mix blends the dry and processed sounds. Feedback returns some of the processed sound to the effect, for example to produce more delay repeats. |
| Threshold / attack / release | Threshold sets the level where a dynamics effect starts working. Attack and release set how quickly it responds and recovers. |
| High-pass / low-pass | Filters that reduce frequencies below or above the selected cutoff, respectively. |
| BPM / subdivision | Tempo in beats per minute, and the note value an effect follows at that tempo. |
| Modifier | A source that moves an assigned effect parameter over a range. |
| MIDI PC / CC | Program Change and Control Change messages. Houston can receive them or send them to other gear. |
| TS / TRS | Tip–sleeve and tip–ring–sleeve jack connections. Audio uses TS and expression uses TRS. |
