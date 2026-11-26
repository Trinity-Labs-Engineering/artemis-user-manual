# Playing live with Houston

On **Jam**, each of the five tiles corresponds to a footswitch. Give the sounds in a song a consistent place underfoot. For example, use switch 1 for a clean verse and switch 2 for a louder chorus. A fifth slot can run the tuner, send a MIDI command or take you to the next song. Use **Home → Songs → Library** to open a saved song, or the musical-note button to return to Jam.

![Houston Jam Page with its five footswitch slots and the active performance panel](assets/screenshots/current/jam.png)

## Build your first song

1. Save the presets you want to play. Two sounds are enough to try this.
2. On Home, choose **Create** on the **Songs** tile. Jam opens with five empty **Add Preset** slots.
3. Tap **Add Preset** in slot 1. In **Presets**, search for your clean sound and tap it. Repeat in slot 2 with the chorus sound. Tap each tile to hear the change.
4. Tap **Save as Song**. Enter a name, pick a colour and optionally add a tag such as the band or show name. Confirm with **Done**. After the first save, the button reads **Save Song**.
5. Select the sound you want to hear when the song opens. Tap the large coloured slot number on the main panel to make it the song default. A check appears on the number. Use **Save Song**, reopen it from **Home → Songs → Library**, then try both switches and compare the starting sound and volumes.

![New song on Jam with five Add Preset slots and a Save as Song button](assets/screenshots/current/song-empty.png)

![Add a preset picker with saved sounds, search controls and a Utilities tab](assets/screenshots/current/song-picker.png)

![Songs library with search, tags, edit and duplicate actions](assets/screenshots/current/song.png)

To rearrange a song, drag a tile onto another position. To use a sound in several positions, tap its **Copy** icon, select the destination tiles, then tap the source tile’s confirmation. To empty one position, tap its remove control and confirm on the tile. The preset stays in the library. Save the song after changing its layout.

Tap **Edit Song Name** on Jam to change the name, tag or colour. To use the layout for a new song, choose **Duplicate** on its card in the Songs library. Give the copy its own name and edit its slots.

### Try a preset with the band

Opening a preset directly from the preset library or recalling one by MIDI lets you hear it alongside the current song. Tap a song slot. **Switch preset** recalls the sound already in that slot. **Copy to slot** assigns the sound you were trying to the chosen position. Save the song if you want to keep that assignment.

![Switch preset or copy dialog offering to recall the sound in slot 5 or replace it with the sound being auditioned](assets/screenshots/current/switch-or-copy.png)

### Add a utility

Tap **+** in a vacant slot, then **Utilities**. Choose **Tuner**, **Recorder**, **Stompbox Mode**, **Global Mute**, **Previous Song** or **Next Song**. A utility performs its action while the sound preset stays available. Song navigation needs another song in the current play order. **Create MIDI Utility** lets you name, test and save a group of outgoing MIDI messages for a slot. [Sending MIDI](SETTINGS.md#send-messages-to-an-external-pedal)

![Utility choices for a Jam slot](assets/screenshots/current/song-utilities.png)

## Switch sounds with your feet

In the usual layout, press a switch to select its sound. Press the active sound’s switch again, or tap its tile again, to open the **Invert Menu**. The tiles now show the actions under your feet. The factory layout is **1 Previous Song**, **2 Next Song**, **3 Tuner**, **4 Recorder** and **5 Exit**. Press **5** to return to your sounds. You can change the first four actions in **Settings → Footswitches and LEDs**.

![The Invert Menu on the Jam Page](assets/screenshots/current/invert.png)

For a sound you only want during one phrase, tap the activation arrow beside **Copy** on its tile. The **Footswitch** panel offers three ways to play that slot.

| Mode | What you do | What you hear |
| --- | --- | --- |
| **Activate on Press** ↓ | Press the switch. | The sound changes immediately. |
| **Activate on Release** ↑ | Press and release briefly. For the hold action, keep your foot down for the time shown. | A short release selects the sound. A hold runs the displayed action and leaves the current sound selected. |
| **Momentary** ↕ | Keep the switch down for the phrase, then release it. | The slot’s sound plays while held. When you lift your foot, the previous selection returns. |

Close the panel with **×** and save the song. These choices belong to individual song slots. A lead preset can be momentary in one song and latch on press in another. Touching a sound tile still selects it immediately.

![Activation choices for a sound slot](assets/screenshots/current/song-slot.png)

Tap **?** on Jam to explore its controls and practise switching with an example song. The example lets you try adding sounds and entering or leaving Invert with your current footswitch assignments. The practice actions leave your performance song and audio alone.

![The first Jam help card and its Example setup button](assets/screenshots/current/song-help.png)

## Set the song tempo and routing

Open a saved song and tap its **BPM** readout. Enter the tempo, between **20 and 360 BPM**, then tap **Apply**. The recorder and MIDI clock share the song tempo. To have a particular effect keep time, assign its tempo control to **Clock** and choose the subdivision you want. [MIDI clock](SETTINGS.md#work-with-midi-clock)

![Song BPM and master input and output routing](assets/screenshots/current/song-tempo.png)

Leave **Master routing** at **Bypassed** to use the inputs and outputs saved in each preset. Enable it when the whole song needs a common stage connection. Choose one input mode and one output mode, then tap **Apply**.

| Setting | Signal path |
| --- | --- |
| **Single** input | Input 1 feeds both buses. |
| **Split** input | Input 1 feeds Bus A and input 2 feeds Bus B. |
| **Stereo** output | Bus A feeds left and Bus B feeds right. |
| **Mono** output | Both outputs carry the bus mix. |

For example, choose **Single** and **Stereo** if one guitar feeds a dry path on the left and a processed path on the right. The override works across the song’s sounds, so you can adapt them to a stage without rewriting their saved loop order.

## Balance your sounds

Select a sound, then tap the **mixer** sliders in the toolbar. Check the preset name above the faders. Play a phrase at normal strength and compare the verse and chorus at the output you use on stage.

![Houston mixer showing the virtual-loop and bus controls](assets/screenshots/current/mixer.png)

- Use the virtual-loop input and master faders to balance what enters and leaves each digital chain. Where a virtual loop is active, the meters help you see the signal while you play.
- Use the Bus A and Bus B faders to balance parallel paths. **M** on a strip mutes that channel. **S** solos it so you can listen to it in isolation. **M** in the toolbar mutes the whole output. Bus B’s phase control reverses its polarity, which you can compare by ear when blending two paths. Bus B’s controls become available when you add a parallel path.
- Tap the expression control above a fader, choose **EXP 1** or **EXP 2**, then **Done**. Choose the unassigned option to return to hand control. Rock the pedal through its range while comparing the two sounds. [Expression settings](SETTINGS.md#expression-pedals)
- Close the mixer with its toolbar button or back arrow. From Jam, choose **Save** to keep changed mixer settings or **Don’t Save** to restore the opening mix. In the Preset Editor, save the preset to keep mixer edits. Reopen the sound and check the balance before the show.

## Stompbox Mode

Tap the pedal icon on Jam, or use a **Stompbox Mode** utility. The five switches become individual on/off controls for physical loops L1–L5. This is a quick way to play the real pedals connected to Artemis.

![Stompbox Mode showing its five switchable loops](assets/screenshots/current/stompbox.png)

Choose **Input 1** or **2** for the instrument. Tap a pedal tile or press its footswitch to enable or bypass the loop. Drag tiles to change the order of enabled pedals on Bus A. Their **L** numbers still identify the physical connections. **Edit Pedalboard** opens the configuration if you want to change the names or assignments. Tap the pedal icon again, or hold a footswitch, to leave Stompbox Mode and restore your previous sound.

## Tune on stage

In **Classic** mode, tap the tuning fork on Jam for the small tuner in the song panel. Double-tap the fork to open the dedicated tuner. In **Full Screen** mode a single tap opens it. Play one string at a time and bring its pitch to the centre of the display. Tap the note or bypass control to switch between muted tuning and an audible output. You can open the tuner from its song utility or Invert assignment too. **Settings → Preferences** offers Classic and Full Screen modes and a choice of tuner faces.

![Houston tuner](assets/screenshots/current/tuner.png)

## Record a loop or play a backing track

Use the recorder icon or a **Recorder** utility. If Houston asks you to **Set up looper**, use the guided setup and save the preset first. For stereo looping it puts Virtual 1 after Bus A and Virtual 2 after Bus B, routes input 1 to the left path and input 2 to the right, and keeps the pedals and effects in the preset. While the recorder is open or playing, other looper-ready presets remain available, and incompatible sounds are greyed out. Stop playback and close the recorder to switch freely again.

![Jam recorder with Post FX and Loop selected, an empty stereo track, and the five recorder footswitch actions](assets/screenshots/current/looper.png)

### Record a first pass

1. Select one of the eight tracks. The touch arrows either side of the track number move between tracks. Choose **Loop** for a repeating phrase or **One Shot** for a take that plays through once.
2. In stereo, tap **Pre FX** or **Post FX** to choose which side of the virtual effects you record. To change back to Pre FX after recording a Post FX track, select an empty track first. In mono the recorder identifies the virtual loop supplying the signal.
3. Enter the BPM or tap **Tap** several times in rhythm. Tap the separate **Tempo** label once to open the timing panel. Set **Beats per bar** (2–128), **Beat note** (2, 4, 8, 16, 32, 64 or 128) and **Count-in bars** (1–4). For a waltz, for example, choose 3 beats and beat note 4. Tap **Tempo** again to close the panel. Double-tap the label to turn the beat flash on or off.
4. Press **2 Record** and play your phrase. Recording starts as soon as you press. Press **2 Stop Recording** at the end of the phrase to finish the take and hear it play back. A track can hold up to five minutes, subject to free space. **Record left** estimates the remaining recording capacity.
5. To hear an introduction before **playback**, turn on **Count**, then press **4 Play**. The transport starts all populated tracks from their trimmed beginnings after the count-in. Press **4 Pause** to stop playback. You can leave the recorder with playback running and play over it on Jam.

### Add a layer or play a backing track

Press **2 Record** on a track that already contains audio to **overdub**. The new performance adds to the existing take while the other populated tracks play. Press **2 Stop Recording** to finish the layer. If you want to keep the new part separate for playback or export, select an empty track first. In Loop mode the earliest completed loop sets the period for subsequent layers. One Shot allows independent take lengths.

| Recorder switch | What it does |
| --- | --- |
| **1 Exit Recorder / Back** | Return to Jam. A loop already playing can continue under the song. |
| **2 Record / Stop Recording** | Start a new take or overdub, then end capture. |
| **3 Previous Track / Clear Track** | On an empty track, select the previous track. On a recorded track, a single press **clears its audio**. To move backwards while keeping a take, use the on-screen track arrow. |
| **4 Play / Pause** | Start or stop playback across the tracks. |
| **5 Next Track** | Select the next track. |

Tap **Zoom** to inspect the waveform. The location control moves across a zoomed clip. Drag the trim handles to set its start and end on the beat grid. With playback stopped, drag a strong-beat handle at the top of the waveform to align the bar line to the recorded downbeat.

To keep a take, choose its track and tap **Export**. Artemis saves a WAV in **Recordings**, named with the song, track number and date/time. For a backing track, copy an MP3, WAV or FLAC file to **Imports** or **Recordings**, finish USB transfer, select an empty track and tap **Import**. [Transfer files](LAUNCHPAD.md)

![Load track 1 listing two WAV files available from Recordings](assets/screenshots/current/looper-import.png)

When loading a song with saved recordings, Houston may ask **Keep Current** or **Overwrite**. Keep Current carries on with the present tape. Overwrite loads the destination song’s tape in its place. Export a take first if you want an independent copy.

## Prepare a setlist

Use the **Setlists** tile on Home when the song order matters. Choose **Create**, enter its name and an optional tag or colour, then open the setlist for editing.

![Houston Setlists](assets/screenshots/current/setlist.png)

1. Choose **Add Songs** or the **+** button. Tap songs in running order, then confirm the selection. The numbers in the picker show the sequence.
2. Drag a row by its handle to reorder. You can also tap its handle and then another handle to move it. Tap one of the occupied slot numbers beside a song to choose the sound that starts that song in this setlist. A missing song is marked in red.
3. To remove a song from this running order, tap the row’s **×**, then confirm. The song remains in the Songs library.
4. Tap the play triangle to begin with the first song, or tap a song row to start from there. On Jam, use the previous/next song controls or their assigned footswitches. Rehearse one transition and check that the next song opens with the intended preset.

![Setlist editor with drag handles and a choice of starting preset on each song row](assets/screenshots/current/setlist-editor.png)

You can also make a setlist straight from **Songs**. Hold the first song card, tap the others in order, then choose **Create setlist**. Naming and confirming starts playback from song one.

[Return to the Artemis User Manual](README.md)
