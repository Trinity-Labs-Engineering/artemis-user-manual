# Houston settings and MIDI

Tap the **Settings** gear to adjust how Houston responds on stage. **Preferences** controls the display and tuner, **Footswitches and LEDs** configures the switches, and **Expression** sets the response of your two pedal inputs. The same screen also offers **TONE3000**, **Updates** and **System**.

![Houston Settings home](assets/screenshots/current/settings.png)

## Display and tuner

Open **Preferences**. Drag **Screen Brightness** to a comfortable level. **Tuner Mode** selects **Classic** or **Full Screen**. Use the **Tuner Model** arrows to choose **Classic**, **Contex** or **Helike**, then open the tuning fork on Jam to try it. **MIDI Map & Help** opens the incoming controller settings and the live PC and CC tables.

![Houston Preferences with global screen brightness, tuner options and MIDI Map & Help](assets/screenshots/current/preferences.png)

## Footswitches and LEDs

Open **Footswitches and LEDs** and choose **1–5** under **Edit Footswitch**. Each switch has two assignment rows. Tap a row’s current function to choose from the list or use its arrows to step through the choices.

![The combined Footswitches and LEDs page](assets/screenshots/current/footswitch.png)

| Control | How to use it |
| --- | --- |
| **Press** | Set the switch’s ordinary Jam action. The factory assignments select sound slots 1–5. |
| **Invert** | Set the switch’s alternate action. A sound slot set to **Activate on Release** also uses this action for a one-second hold. Switch 5 keeps **Exit** in Invert so you can always return to the song. |
| **LED Brightness** | Adjust the overall level of the five switch lights. |
| **LED Behavior** | **All On** lights occupied slots and marks the active sound in white. **Active Only** lights the selected sound and active utilities. |
| **LED Animations** | Switch the light animations on or off. |

For example, to tune with a long press of switch 3, select **3**, set its **Invert** action to **Toggle Tuner**, then open your song on Jam. On sound slot 3, tap the activation arrow, choose **Activate on Release**, close the panel and save the song. A short press and release selects the sound. Holding for the displayed second opens the tuner. This gives you both actions on one switch. [Jam footswitch modes](PERFORMANCE.md#switch-sounds-with-your-feet)

## Expression pedals

Connect a compatible expression pedal to **EXP 1** or **EXP 2** and open **Settings → Expression**.

![Expression page with source selection, range handles, live values, smoothing and curve](assets/screenshots/current/expression.png)

1. Select the matching **EXP** number. Enable the source with its power button.
2. Move from heel to toe while watching **In** and **Out**. In shows the incoming value. Out shows the value after smoothing, response curve and output limits.
3. Begin with **Min 0**, **Max 127** and **Linear** for full travel. Drag the lower and upper handles inward to limit the values sent from this source. For example, a maximum of 100 limits every full-toe sweep from this input.
4. Increase **Smooth** if the value flickers while your foot is still. Higher settings smooth out more movement but respond more slowly. Choose **Slow Start**, **Fast Start** or **S-Curve** if you want a different response through the sweep.

To use the pedal for wah, open the effect’s focus view in a preset. Select the sweep control and open its expression panel. Choose **EXP1** or **EXP2**, set the useful minimum and maximum for that parameter, and choose **Normal** or **Inverted** for the direction. Play while sweeping the pedal and save the preset. This parameter range lets you limit just the wah while keeping the full source range available for other sounds. You can also assign a physical expression pedal to a mixer strip. [Using the mixer](PERFORMANCE.md#balance-your-sounds)

## Names, tags and colours

Open the edit control on a saved preset, song or setlist to change its name, tag and colour. Tap a swatch, then **Done** to keep the change. Colours help identify sounds and songs on Jam. A tag such as “Studio” or a band name makes the item easier to find in its library. Choose physical pedal colours when you edit the pedal in **My Pedalboard**.

![Name, tag and colour choices for a library item](assets/screenshots/current/palettes.png)

## Device settings in Houston

![Houston System page with storage, software information, archives and reset options](assets/screenshots/current/system.png)

- **TONE3000** connects your account for browsing tones and working with captures. **Tone Library** on Home is where you browse models for your sounds.
- **Updates** opens the device updater. Save open edits before starting an installation. The download arrow on the Settings toolbar also opens this page.
- The **USB** symbol on the Settings toolbar opens **USB transfer**. Enable transfer before copying files to or from your computer, eject the drive on the computer, then finish transfer on Artemis so the device can read the files again.
- **System → Storage** shows user-file and device-data usage. Tap it for a breakdown. **About** shows installed Artemis OS and Launchpad versions.
- **System → Archives** can create a dated archive on the transfer drive or restore a selected archive. Save your edits first. Restore closes Houston and replaces its current data. Use **Flatten incompatible routing in older archives** when you need the offered compatibility conversion.
- **Reset Houston data** clears saved Houston data including presets and pedalboards. **Full factory reset** also removes recordings, backups, TONE3000 sign-in, network settings and browser data. Copy the archive and any recordings you want to keep onto another drive before confirming a reset.

![TONE3000 connection status in Houston with the account name concealed](assets/screenshots/current/houston-tone3000.png)

![Houston Updates ready to check for a release](assets/screenshots/current/houston-updates.png)

![Enable USB data transfer from Houston Settings](assets/screenshots/current/houston-usb.png)

## Control Houston with MIDI

To recall a sound from a floor controller, connect its five-pin **MIDI OUT** to **Artemis MIDI IN**. For the reverse direction, connect **Artemis MIDI OUT** to the external pedal’s **MIDI IN**.

1. Open **Settings → Preferences → MIDI Map & Help**. You can also open **Receive MIDI** from the Preset Editor’s MIDI button.
2. Set the **Input channel** to match your controller, from **1–16**. Choose **Receive**. **Thru** also forwards incoming MIDI to the next device, while **Off** disables mapped incoming control.
3. Open a song with an assigned sound in slot 1. Send **Program Change 1** on the selected channel. Houston recalls that slot. Houston displays MIDI numbers **0–127**. If your controller displays programs **1–128**, check its numbering convention.
4. For a specific library preset, song or setlist, look up the item in the live **Control Change (CC)** table. Copy both the controller number and the value. Recheck the live list when you reorganise the library.

![Houston receive page with the live PC and CC maps and global input settings](assets/screenshots/current/midi-mapping.png)

### Link your external pedals

Open **My Pedalboard**, choose the board you use and open its **MIDI devices** button. Choose **MIDI Librarian** to browse named devices or **+** to enter your own device name. Set each pedal’s channel to match its receive setting. Choose its **Physical pedal** if it is in an Artemis loop, or leave **External device / no loop** for equipment controlled only by MIDI.

![MIDI devices for the selected pedalboard](assets/screenshots/current/midi-devices.png)

In **MIDI Librarian**, search by manufacturer or device. Open an entry to read its available setup notes and PC/CC functions. Use the star for favourites. A device on your board, or a favourite waiting for a channel, also appears in the MIDI strip on My Pedalboard. With the pedal library drawer closed, use the strip’s arrows to see the remaining devices and tap a channel to assign it. The strip includes Artemis’s own receive channel.

The librarian includes Morningstar’s OpenMIDI device definitions. Use **New MIDI device** and **Add function** for a pedal or command of your own. A local function can have a name, a PC or CC number and, for a CC, a value range and value labels. Save the device, link it to the board and use its named functions when building a message.

![MIDI Librarian device browser](assets/screenshots/current/midi-library.png)

## Send messages to an external pedal

![Preset MIDI menu offering Send MIDI, Receive MIDI and MIDI clock](assets/screenshots/current/midi-menu.png)

To change an external pedal at the same time as your sound, open that sound in the Preset Editor, tap the MIDI socket symbol and choose **Send MIDI**.

1. Choose an empty row or tap **Add message** for another one. Select **PC** or **CC**, then enter the destination channel. For PC, enter the program. For CC, enter both the controller number and its value.
2. Alternatively, use the library button to choose a linked device and named functions. The device’s channel and the available functions appear in the row.
3. Tap **Send** on the row and check the pedal’s response. For example, to call a pedal’s program 12 on channel 2, test a PC row with channel 2 and program 12.
4. Add further rows in the order you need. Drag their numbered handles or tap two handles to reorder them. **Delete** removes a row.
5. Save the preset. Select a different sound and return to hear the change and check the whole sequence.

![MIDI Send editor with a Program Change set to channel 2, program 12](assets/screenshots/current/midi-send.png)

For a command you want on its own footswitch, tap a vacant Jam slot and choose **Utilities → Create MIDI Utility**. Enter a name and at least one complete message. Test the rows, save the utility, assign it to the slot and save the song. Pressing the switch now sends that sequence.

![MIDI utility editor](assets/screenshots/current/midi-utility.png)

## Work with MIDI clock

Open the Preset Editor’s MIDI menu and choose **MIDI clock**. Receive and Send appear together.

![MIDI clock reception and output controls](assets/screenshots/current/midi-clock.png)

- To follow an external source, connect its MIDI OUT to Artemis MIDI IN and start its clock. **Receive** shows the detected BPM and a lock or running indicator. **Waiting for MIDI clock** means the page has yet to detect a usable clock.
- To set the pace from Artemis, enter an **Output tempo** between **20 and 360 BPM** and tap **Start**. Use **Update** after changing a running tempo, then **Stop** when you finish. Set the external pedal to follow its MIDI input. Clock is sent at 24 pulses per quarter note and uses no MIDI channel.
- Open an effect’s focus view, choose an eligible tempo control, open its expression panel and select **Clock**. Choose a subdivision that fits the effect’s range, then save the preset. With the source set to **None**, a tempo-enabled control can instead use a manual BPM or **Tap tempo**.
- When passing the incoming clock through Artemis, use a single clock source and a one-way connection through the devices. A cable leading back to the source can cause duplicated messages or unstable tempo.

## MIDI implementation

The following numbers are the messages as transmitted. On the receive page, **Function** identifies the action or the specific item currently assigned to an address. For editor bypass commands, open the relevant preset editor.

| Program Change | What it does |
| --- | --- |
| 0 | Toggle tuner. |
| 1–5 | Select Jam slot 1–5. |
| 6–10 / 11–15 | Press / release the corresponding footswitch. Pair a press with its release, for example 6 then 11 for switch 1. |
| 16 | Toggle recorder. |
| 17–21 | Remove the assignment from Jam slot 1–5. |
| 22–26 | Copy the active preset into Jam slot 1–5. Save the song to keep a layout change. |
| 27 | Toggle global loop bypass. |
| 28–34 | Toggle bypass for physical loop L1–L7. |
| 35–36 | Toggle bypass for Virtual 1 / Virtual 2. |
| 37–38 | Toggle Virtual 1’s amp NAM / IR stage. |
| 39–40 | Toggle Virtual 2’s amp NAM / IR stage. |
| 41–43 | Bluetooth MIDI connection functions, in order: send mapping over SysEx, heartbeat, acknowledge heartbeat. |
| 123–127 | In order: open Jam, open the active Preset Editor, go Home, open the mixer, save on the current page where supported. |

| Control Change | Value | What it does |
| --- | --- | --- |
| 0 | 0–127 | The map calls this **Set Currently Selected Parameter**. Houston passes the value to its Bluetooth MIDI expression control for a target using that source. |
| 1–60 | 0–127 | Recall a preset from the library. |
| 61–121 | 0–127 | Load a song from the library. |
| 122 | 0–127 | Load a setlist from the library. |

If you programmed a controller for Houston 1.0, check the recorder, slot-edit and bypass buttons against this table. Those functions now use **Program Changes 16–40**. If a pedal responds to a Send test but not when changing sounds, check that you saved the preset, then recall it from another sound.

[Return to the Artemis User Manual](README.md)
