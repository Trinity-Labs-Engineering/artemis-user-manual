# Building a preset

A preset remembers a sound, from the input jack through your real pedals, digital effects and mixer to the outputs. Start by telling Houston where the real pedals are plugged in. Once that matches the cables, you can change their order for each song without rewiring the board.

[User manual](README.md) · [Digital effects and captures](EFFECTS.md) · [Playing live](PERFORMANCE.md)

## My Pedalboard

On first use, tap **Open My Pedalboard** on the **Make Artemis Yours** screen. To return, press the **tl** button briefly and choose **My Pedalboard**, or tap its tile on Houston's Home page. The numbered button in the top bar switches boards. Open it and tap **+** to add a setup. You can keep up to five, for example one for your gigging board and one for the studio.

![Make Artemis Yours welcome screen with the Open My Pedalboard button](assets/screenshots/current/first-run.png)

| An empty board | A board with three pedals assigned |
| --- | --- |
| ![Empty board showing the five reorderable loops and two fixed loop positions](assets/screenshots/current/pedalboard-empty.png) | ![Octave, Turbo Distortion and Reflector assigned to loops 1 through 3 above the board’s MIDI devices](assets/screenshots/current/pedalboard-main.png) |

1. With the amplifier turned down, connect a loop's **SND** to the pedal input and the pedal output to the matching **RTN**. Power the pedal and switch its effect on. Leave unused sockets and their on-screen slots empty.
2. Tap an empty loop or open the **Library** drawer at the bottom. Tap **Add Pedal**, give the pedal a recognisable name, and choose its category and colour. Tap **Add**. You can create a category in the category strip if yours is missing.
3. Drag the pedal from the library onto the number printed beside its send and return. The library keeps its card for use elsewhere. For a stereo pedal connected across L6 and L7, place the same card in both positions.
4. Close the drawer and check each assignment against your cables. Use the pencil to change a pedal's details. Removing an assignment from a slot lets you put something else there.
5. If a pedal accepts MIDI, open the **MIDI Librarian** to add it to your favourites. The **MIDI devices** strip on the board shows channel assignments. Swipe through it to find your device and match its receive channel. [MIDI setup](SETTINGS.md)

![Physical pedal library drawer](assets/screenshots/current/pedal-library.png)

![Choosing a name, category and colour for a physical pedal](assets/screenshots/current/add-pedal.png)

For example, wire an octave pedal to **L1**, an overdrive to **L2** and a stereo chorus to the **L6/7** left and right jacks. Assign those three pedals to the corresponding slots. This describes the board even when all three pedals are bypassed in a particular preset.

| Loop on the case | Where you can place it in a preset |
| --- | --- |
| L1, L2, L3 | Any free physical position on Bus A or on Bus B's Effects path. |
| L4, L5 | Any free physical position on Bus A. |
| L6, L7 | Fixed end positions on the output paths. Use them separately or together for a stereo effect. |

## Your first preset

1. On the Home page find **Presets** and tap **Create**. From a song you can also tap **Add Preset** in an empty slot, then **Create New Preset**.
2. On **Choose a Starting Template**, choose **Full**. Connect your instrument to input 1 and the left output to your amplifier. The fresh Full preset starts with Path A on input 1, Bus B off and both outputs set to **MIX**.
3. Play a chord. Open the **Mixer** with the sliders icon if you need to raise Bus A or clear a mute. If the orange speaker icon says **Audio muted**, name and save this first preset, then select its card in **Home → Presets → Library** to enable audio. Start at a comfortable listening level before adding effects.

![Full, Looper and Virtual Only starting templates](assets/screenshots/current/preset-templates.png)

| Template | When to choose it |
| --- | --- |
| **Full** | Build a sound around physical loops, digital effects or a mixture. Add a second path when you need one. |
| **Looper** | Start with stereo recording and playback set up. Input 1 feeds Bus A and the left output, input 2 feeds Bus B and the right output. VL-1 and VL-2 are enabled at the ends of their respective buses. |
| **Virtual Only** | Work directly with two digital chains on one screen. Each row has pedal positions and an amp/cab section. The routing controls and mixer are available in the editor, and the preset is already looper-enabled. |

![Virtual Only shows both chains, their amp and cab stages, mixer and output assignments together](assets/screenshots/current/virtual-only.png)

### Add a drive pedal and a delay

1. Open the drawer at the bottom of the Full editor. Drag a drive pedal you assigned in My Pedalboard, such as the Turbo Distortion shown below, to the first pedal position on the top path. Try double-tapping the card while playing. You should hear the pedal switch in and out. Leave it enabled.
2. Tap the empty chip at **Post** on the top path and choose **Virtual 1**. You can also hold the virtual-loop tile in the drawer and drag it to the chip. The loop now receives the sound of your drive pedal.
3. Tap the placed loop to open **Virtual Loop 1**. Tap its first empty pedal position, choose **Pedals**, then **Delay**, and select **Digital Delay**. Play short notes while you adjust **Time**, **Feedback** and **Level**. Low feedback makes it easier to hear where the first repeat lands.
4. Close the effect with the back arrow and return to the routing page. Tap the preset title or its pencil to name the sound, for example **Lead Echo**. Use **Preset settings** to choose a tag and colour.
5. Leave the editor and choose **Save** in the save prompt. Recall another sound, then load **Lead Echo** again to check the level and delay.

![The Full preset drawer with hardware and virtual loops](assets/screenshots/current/preset-drawer.png)

![Preset settings with the editable name, tag and colour](assets/screenshots/current/preset-settings.png)

On the routing page, swipe across a placed virtual loop to preview its pedals, amp and cab. Tap a preview to edit that item. A double-tap on the overview bypasses the whole loop. A double-tap on an individual preview bypasses that effect. Hold and drag the loop to an empty chip to move the chain. Removing a V1 or V2 block from the main chain clears the effects you configured inside that loop. If you want to hear the route without the loop and keep those settings, double-tap the block to bypass it. **Undo** and **Redo** appear when there's an edit to reverse or restore.

## Routing basics

Pedals along one bus process the signal in series. The Full editor reads left to right. Each input circle shows the physical input feeding its path. With Bus B enabled the two output circles select the paths sent to the left and right jacks. Follow the coloured lines through the pedals to see what reaches the mixer and the final L6 and L7 loops.

![An example Full preset with two parallel buses, three hardware pedals and two orange cables linking the virtual loops](assets/screenshots/current/preset-editor.png)

### Choosing Bus B

Use the three cable buttons at the bottom of the Full editor. From left to right they select **Off**, **Dry** and **Effects**.

| Bus B control | What you hear | An example |
| --- | --- | --- |
| **Off** | Path A feeds both MIX outputs. Bus B is muted. | A mono chain feeding one amplifier. |
| **Dry** | A copy of the input feeding Path A travels down Bus B before the effects. The dry input follows the Path A selector. | Keep a bass attack intact beneath a heavily driven Bus A. Set the output to MIX and bring up Bus B in the mixer. |
| **Effects** | Two independently configurable chains. Tap each input circle to select input 1 or 2. | Choose input 1 for both paths to run two sounds from one guitar. For a stereo source, choose input 1 for A and input 2 for B. |

| Dry | Effects |
| --- | --- |
| ![Dry path connecting the input to the output mixer](assets/screenshots/current/preset-dry.png) | ![Two independently routable effects paths with their own input and output selectors](assets/screenshots/current/preset-parallel.png) |

Tap the output circles to step through the available choices. **L** carries Bus A, **R** carries Bus B and **MIX** combines the two buses. The double-arrow control swaps left and right output assignments. With Bus B off, MIX is fixed. Choosing **Off** when a second path is in use asks you to confirm removal of its placements. Its pedals and configured digital effects are available again in the drawer.

If a physical pedal won't drop on Bus B, check its loop number. Houston can show the compatible pedals on your current board. To use a pedal wired to L4 or L5 in a parallel chain, move its cables to an available L1–L3 loop and update My Pedalboard first.

### Placing V1 and V2

Each virtual loop processes one mono signal. You can place both on one bus at different positions, or one on each effects bus. If Houston reports **Virtual routing unavailable**, check the device connection and complete any firmware update offered by Launchpad before using these positions. The six chip positions relate to **positions on the screen**. Changing the order of your real pedals changes which pedals play before and after the virtual loop.

| Position | Bus A | Bus B |
| --- | --- | --- |
| **Pre** | Before physical position 1 | Before physical position 1 |
| **Mid** | After position 2 | After position 1 |
| **Post** | After position 5 | After position 3 |

For an octave pedal followed by a virtual drive followed by a real delay on Bus A, put the octave pedal in position 1, the virtual loop at **Mid** and the delay in position 3. The empty second position can stay empty. A physical stereo chorus connected to L6/7 comes after the bus mix. Double-tap its two fixed cards to enable or bypass the required channels.

### Splitting a virtual signal

Use a split to feed one virtual loop from a second point in the route. For example, put V1 at Bus A **Pre** and V2 at **Post**. A tap taken **before** V1 gives V2 some clean instrument signal even if the pedals between them are driven hard. A tap taken **after** V1 carries V1's processed sound.

1. Place both virtual loops in the Full editor. Look for the small **+** ports to the left (before) and right (after) of the sending loop.
2. Tap the wanted port, or drag it onto the receiving loop. Follow the new cable's arrow. On the same bus the source must come before the receiver. Houston offers connections that avoid feeding a processed signal back into itself.
3. Tap the receiving loop and find **Input blend**. Move the slider towards **Normal** for its usual input, or **Split** for the signal on the new cable. Tap an end for 100% of that input. Both virtual loops must be enabled to hear the split. To remove a cable, tap its **−** on the main routing page. Save the preset.

![Virtual Loop 2 receiving both taps from Virtual Loop 1, with 19% normal input and 81% split signal](assets/screenshots/current/input-blend.png)

### Using the mixer, CTRL and input buffers

![Preset mixer with its virtual loop and analogue bus controls](assets/screenshots/current/mixer.png)

Open **Mixer** from the preset or virtual editor. The **VL-1 Input** and **VL-2 Input** strips set the signal into the digital chains. Their **Master** strips trim the signal coming back. **Bus A** and **Bus B** set the levels of the complete paths. When balancing two chains, solo one to hear it, then release solo and listen to the mix. If the blend sounds thin, try Bus B's polarity control while listening to both buses together.

**CTRL 1** and **CTRL 2** operate relay contacts for compatible external footswitch inputs. For example, connect CTRL 1 to your amplifier's channel-switch jack, open **CTRL outputs** in the preset bar and select **1**. Compare the two states on the amp and save the one you want with this sound.

The triangle with a line through it in the top bar controls the **input buffers**. Tap it and confirm **Disable buffers** if you want an unbuffered path for a pedal sensitive to the guitar pickup. Both inputs change together. Tap it again to re-enable the buffers. Compare the level and tone before saving.

| Switching an amp channel | Changing input buffers |
| --- | --- |
| ![CTRL menu with independent buttons for outputs 1 and 2](assets/screenshots/current/ctrl-outputs.png) | ![The confirmation that appears before disabling both input buffers](assets/screenshots/current/input-buffers.png) |

### Making an existing preset looper-ready

Open **Looper settings** in the preset bar and select **Enable looper**. Houston sets V1 to Bus A Post and V2 to Bus B Post, and keeps both enabled. You can still edit their effects. Set both paths to your connected input if you play one guitar into a stereo mix. Save the preset. While the looper is open or playing, only other looper-ready presets are available for switching. The Invert Menu remains accessible. [Looper and performance controls](PERFORMANCE.md)

![Houston previews the stereo input, post-loop and output assignments before enabling the looper](assets/screenshots/current/looper-setup.png)

## Inside a virtual loop

![The virtual loop editor with pedal positions and the amp and cab stages](assets/screenshots/current/virtual-loop.png)

Each loop has five digital pedal positions followed by an optional amp and cab. **V2-1** means the first *digital pedal* inside Virtual Loop 2. The drawer along the bottom switches between **Pedals**, **Amps** and **Cabs**. Tap the next empty position before choosing a pedal, or drag from the drawer. Choose a category to browse that part of the library.

![Virtual effect library with pedal categories](assets/screenshots/current/effect-library.png)

- **Change the order.** Hold a placed pedal and drag it to another position. Drag to the bin to remove it. Once a model is in this loop, the library offers the other models available for placement. Selecting another NAM pedal collection replaces the current NAM pedal in that loop.
- **Compare sounds.** Double-tap a pedal, amp or cab to bypass it. Double-tap the small **FX** loop icon to the left of the pedals to bypass just the pedal group while leaving the amp and cab available. The power control for the virtual loop bypasses the complete digital chain. Tap **S** to hear just the virtual loop you are editing. In **Virtual Only** each row has its own **S** beside the mixer. Tap it again to hear the whole preset. Looper-ready presets keep both chains enabled.
- **Edit a control.** Tap the pedal to open its focus view, then drag a knob up or down and watch the value readout. A double-tap resets a knob to its default. On pedals with artwork, the zoom button enlarges the controls. Scroll or use the control-page buttons where provided. The arrows beside the focus title move to the previous or next effect.
- **Check processing load.** Tap the virtual-load gauge for the loop you are editing. Green is below 60%, amber is 60–79% and red is 80% or higher. A full meter with clicks or dropouts is a cue to remove a demanding harmony effect, reduce the number of NAMs or distribute the processing across the two loops. The detail view also shows CPU temperature. Houston displays a temperature warning at 70°C and repeats it if the CPU reaches 80°C. If this appears, follow the prompt to contact Trinity Labs customer support.

| Zoom in on a pedal | Check virtual load |
| --- | --- |
| ![Zoomed controls on the Yen Drive pedal](assets/screenshots/current/pedal-zoom.png) | ![Virtual load gauge and CPU temperature for the active loop](assets/screenshots/current/virtual-load.png) |

### Expression, tempo and modifiers

Use **EXP** at the lower left of a focus view to move a control with your foot. Open the panel, tap a control and choose **EXP1** or **EXP2**. Set the minimum and maximum, choose **Normal** or **Inverted**, then play while moving the pedal. **None** releases the assignment. For port enablement and calibration, see [Settings and MIDI](SETTINGS.md).

![Voice assigned to EXP1 with a minimum, maximum and direction setting](assets/screenshots/current/effect-expression.png)

Time and rate controls that support **Clock** also offer a subdivision. Select **Clock** and check for a received BPM. With no assignment you can enter a manual tempo or tap it where offered. A delay's on-pedal readout gives the time in milliseconds. The tempo panel lets you work in BPM instead.

Use **MOD** at the lower right when you want a control to move automatically. Open it, tap the control and choose a source. Each parameter takes one assignment. Selecting a modifier for a parameter replaces its expression or clock assignment.

![Modifier source and parameter range in effect focus](assets/screenshots/current/effect-modifier.png)

| Source | Try it |
| --- | --- |
| **LFO** | Sweep a wah slowly. Choose sine, triangle, square or sawtooth, set the rate, then narrow the parameter range to taste. |
| **Envelope** | Make the sweep follow your picking dynamics. **Sense**, **Attack** and **Release** determine how strongly and how quickly the clean input opens and closes it. |
| **Pitch tracker** | Move a control with the pitch of the note you play. Set the low and high notes for your instrument and add smoothing for gentler changes. |
| **Random** | Vary a parameter in steps. Use **Rate**, **Smooth** and a narrow range for subtle variation. |

Tap **Invert** to reverse the movement, **Pause** to hold the modifier or **Remove** to clear it. An active EXP or MOD footer button is green. Double-tap the button to bypass that group of assignments on the focused effect. It turns red and preserves your settings. Double-tap again to resume. Save the preset to keep the setup.

## Finding and sharing your sound

On Home, choose **Presets → Library**. Tap a preset name to load it, or **Edit** to change it. Search by name or sort by date added, name, tag, pedal count or bank, then use the arrow control to reverse that order. Check any resource warning on a card, particularly after moving model files or changing pedalboards.

![Saved presets with Edit and Duplicate actions](assets/screenshots/current/preset-library.png)

Songs refer to the saved library preset. To make a louder version for just one song, **Duplicate** the original, edit and name the copy, then assign that copy to the song. **Check modelled amp levels** can appear for older presets. Lower your listening level, open the named sound and balance the amp level again before saving.

[Choose an effect, amp, cabinet or capture](EFFECTS.md) · [Arrange presets into songs and setlists](PERFORMANCE.md)
