# Launchpad

Open Launchpad to copy a backing track, download a capture, install an app or back up the board before a gig. Artemis normally starts in Houston. Save your edits, briefly press and release the physical **tl** power button to open the Home pop-up, tap **Launchpad**, then confirm **Return to Launchpad**. If your Artemis has a saved preference to start in Launchpad, tap the **TL** logo at the top to open Houston.

For a quick Wi-Fi change, tap the Wi-Fi icon on Houston’s Home screen. The **Settings** toolbar in Houston has shortcuts for software updates and USB transfer. [Device settings in Houston](SETTINGS.md#device-settings-in-houston)

[Artemis user manual](README.md) · [Apps and websites](#apps-and-websites) · [Wi-Fi](#connect-to-wi-fi) · [Files](#files-and-libraries) · [Updates](#update-artemis) · [Backups](#back-up-and-restore) · [Device settings](#device-settings) · [Troubleshooting](#troubleshooting)

## Find your way around

The grid, folder and gear at the top open **Apps**, **Files** and **System**. **Back** (left arrow) retraces your steps. **Home** (house) brings up the Houston card in Apps.

![Launchpad Apps group with Apps, Websites and Packages](assets/screenshots/current/launchpad-navigation.png)

| I want to… | Where to go |
| --- | --- |
| Play through my board | Tap the **TL** logo at the top, or the orange play button on the **Houston** card. |
| Install an app or open a website | **Apps → Packages** or **Apps → Websites**. Installed apps appear under **Apps → Apps**. |
| Bring in a capture, IR or audio file | Tap **Files**, then the large **NAM**, **IR** or **Tracks** tile. The small **Library** button on each tile opens your existing files. |
| Connect to Wi-Fi, check for an update or share files over USB | Use the Wi-Fi, download or USB icon at the top. For a USB software update, use **System** and the blue **USB** button on the Updates tile. |
| Shut the unit down | Tap the red power icon and confirm **Shut Down**. Wait for shutdown to finish before disconnecting DC power. |

![Houston card in Launchpad showing the Armstrong 1.1 release and orange play button](assets/screenshots/current/launchpad-apps.png)

### Navigate with the footswitches

On the three group screens, FS3 and FS5 highlight the previous or next tile and FS4 opens it. On a carousel, FS3 and FS5 move between cards and FS4 runs the selected card’s main action. FS1 and FS2 scroll the current list or move to the previous or next page when there is no more content to scroll. You can also tap the on-screen arrows.

A wired MIDI controller can send the same footswitch events. The factory **press** messages for FS1–FS5 are PC 6–10 respectively, numbered from zero. A controller that displays programs 1–128 shows these as 7–11. Launchpad can use customised footswitch mappings and follows Houston’s selected receive channel and MIDI input mode. [Set up MIDI input](SETTINGS.md#control-houston-with-midi)

## Apps and websites

Open **Apps → Apps** and swipe across the cards or tap the arrows. Each card describes what the app does. For example, **Houston** opens your pedalboard and **VNC** shares its screen with another computer. The cards depend on the software installed on your Artemis.

### Install or remove a package

1. Connect Artemis to Wi-Fi, open **Apps → Packages** and find the app you want.
2. Read **Setup** on the card. Tap **Install** and follow the prompts. Some third-party apps have a **Proceed anyway** confirmation.
3. Return to **Apps → Apps**, find the installed card and tap **Launch**. The card also offers **Update** or **Remove** when supported. **Clean Up** on an uninstalled package clears an incomplete download.

![Packages carousel showing the Steam setup notes, Clean Up and Install](assets/screenshots/current/launchpad-packages.png)

The catalogue includes **MuseScore 4** for scores, **Mixing Station** for compatible mixers, and **Files** for browsing on the device. Other choices include VNC, btop, Steam, Moonlight, Chiaki-ng and RetroArch. Read each card for any setup a companion computer or console needs. In graphical apps with a keyboard button, select a text field, tap the keyboard button, then use **Hide** when finished.

### Terminal, Files and recovery tools

On a development unit, choose **Apps → Apps → Terminal → Launch**. At **PASSWORD**, enter the password for the device’s development account (`dev`) and press **Enter**. Tap the screen and open the corner toolbar for the on-screen **Keyboard**. Each character appears as a dot.

In the Artemis tools menu, FS1 or FS3 moves up, FS2 or FS5 moves down, and FS4 opens the highlighted choice. The toolbar’s **More** button opens extra keys, and the **Lines** slider changes how much text fits on screen.

![Artemis terminal tools menu with AppMan, Files and recovery actions](assets/screenshots/current/launchpad-terminal.png)

**AppMan** groups optional apps under Utility, Music and Gaming. Use FS1 and FS2 to browse and FS4 to select. FS3 switches to downloaded apps and FS5 launches the selected app.

![AppMan main menu showing Clock, Bluetooth and the Utility, Music and Gaming groups](assets/screenshots/current/launchpad-appman.png)

**Clock** fills the screen with the time. FS1 and FS2 change the upper and lower colours. Press FS3, FS4 or FS5 to return. For the built-in games, open **Utility → Calculator** (mathstemis). Browse with FS3 and FS5, press FS4 to play, and tap **tl** or press **Q** to leave a game. From the game picker, FS1 returns to AppMan.

**Files** opens the same folders you see when you connect Artemis to a computer for USB transfer. With the Artemis **Files** package installed, FS1 and FS2 move through the list, FS3 opens the parent folder and FS4 opens the selected item. FS5 cycles actions, including **Select for move**, **Delete** and **Quit**. To move a file, select it, browse to the destination and choose **Move here**.

When the Artemis file manager is unavailable, **Files** opens another installed file manager. In **Midnight Commander**, shown below, the arrow keys and **Enter** browse folders, **Tab** switches panels and **F10** quits. On the touchscreen, find **F10** under **More**. Some units may open **ranger** or **nnn** instead. If the menu reports that no file manager is installed, return to **Apps → Packages** and install **Files**.

![Midnight Commander’s left panel listing Downloads, Imports, Recordings, Updates and backup ZIPs on the Artemis transfer drive](assets/screenshots/current/launchpad-terminal-files.png)

**Exit** leaves the tools menu. In the development terminal this takes you to the shell, where typing `exit` and pressing Enter returns to Launchpad. **Close** in the toolbar ends the terminal and the program running in it. Close the terminal before starting a USB transfer or installing system software.

If the usual launcher repeatedly fails to open, Artemis can start the same tools menu in a separate recovery terminal. **Exit** there retries the normal launcher. **Repair Houston** reflashes the hardware firmware and restarts the audio and display software. **Roll Back Update** selects the other installed system to start on the next restart. Use those actions when recovering the board and keep DC power connected throughout. To reach that recovery terminal from the development Terminal, open its toolbar, choose **Debug Mode** and confirm.

### Share the screen with VNC

Open the **VNC** card and choose **Launch**. On a computer on the same network, open TigerVNC and enter the exact address shown on Artemis, including the double colon and port number. Enter the temporary username and password from the device, including the hyphens. Press **FS4** or **Enter** on Artemis to leave the connection screen while sharing. Open VNC again to stop sharing. Restarting the device ends the session.

![The VNC app card with its setup instructions and Launch control](assets/screenshots/current/launchpad-vnc.png)

### Browse a website

Open **Apps → Websites**. Choose a card such as **Ultimate Guitar**, **Trinity Labs** or **Google**, then tap **Open**. Tap the address field in the browser to enter a web address or search. Use the heart to save the current page to Websites. The magnifier adjusts zoom. The speaker opens volume, mute and mono/stereo output controls.

![Websites carousel showing the Ultimate Guitar card](assets/screenshots/current/launchpad-websites.png)

The toolbar hides as you scroll. Tap the chevron at the top to bring it back. The download strip shows progress even when the toolbar is collapsed. To return to Launchpad, tap the thin bar at the bottom centre or swipe up starting on the bar.

## Connect to Wi-Fi

1. Tap the Wi-Fi icon at the top, or open **System → Wi-Fi**. Tap **Refresh** to scan.
2. Tap your network in the list. For a hidden network, enter its name in **SSID**. Enter the password if required. The eye lets you check what you typed.
3. Tap **Connect** and wait for **Connected** alongside the network. In a hotel or venue that requires a browser login, tap **Web Sign-In** after connecting and complete the venue’s sign-in page.
4. **Disconnect** ends the connection. **Forget** beside a network removes the saved connection details.

![Launchpad Wi-Fi list and connection actions, with local network names concealed](assets/screenshots/current/launchpad-wifi.png)

### Pair a Bluetooth MIDI transmitter

If you use Shuttle on Android or Linux, you can pair it to control Artemis wirelessly. Opening the receiver for the first time restarts Artemis, so save any work first.

1. Open Launchpad’s Wi-Fi page. Tap the **Wi-Fi** title quickly ten times within five seconds. Choose **Enable and restart**.
2. After restart, return to the Wi-Fi page and tap its title to switch to **Bluetooth MIDI**. Start advertising in Shuttle.
3. Tap **Refresh**, select your transmitter, tap **Pair** and accept the request on the transmitter. Keep it advertising until Artemis reports a connection.
4. Use **Sync maps** to request a fresh copy of the control maps. **Forget** removes the pairing. **Disable** turns the receiver off until you opt in again.

![Bluetooth MIDI setup prompt with Cancel and Enable and Restart](assets/screenshots/current/launchpad-bluetooth.png)

## Files and libraries

The **Files** screen shows free space and three kinds of media. Tap the large tile to bring in files, or its **Library** button to see what is already available. In a library you can search, sort by name or date, or use the arrows beside the search field to jump to the next library.

![Files screen showing Storage and the import and Library controls for NAM, IR and Tracks](assets/screenshots/current/launchpad-files.png)

### Get a NAM or IR from TONE3000

A NAM capture recreates an amplifier, an amp and cab together, or a pedal. An impulse response (IR) is commonly used for a speaker cabinet. Check the capture type before choosing where to put it in your sound.

1. Connect to Wi-Fi. Tap **Files → NAM** or **Files → IR**. On **Discover**, choose **Open Website** to browse TONE3000.
2. Browse or search for a tone. Check its capture type and files, then tap **Download Tone**. If the site offers a choice, select the download to the device. Wait for the browser’s download strip to finish.
3. Use the bottom-centre bar to return to Launchpad. Open **Files → NAM → Library** or **Files → IR → Library** using the small folder button. A tone can contain several files. Artemis unpacks supported website downloads and stages the captures or responses for Houston.
4. Open Houston to complete import. If a NAM pack needs sorting, choose **Amp Captures** or **Pedal Captures**. **Choose Later** defers the decision. Open the appropriate amp, pedal or cab slot in a virtual block, select the imported sound, then save your preset. [Use a NAM in a preset](EFFECTS.md#using-nam-captures-in-a-preset) · [Work inside a virtual loop](BUILDING.md#inside-a-virtual-loop)

![NAM discovery page with Open Website for TONE3000 captures and Transfer From Computer for local files](assets/screenshots/current/launchpad-nam-import.png)

![TONE3000 website on Artemis, with Browse and Search](assets/screenshots/current/launchpad-tone3000.png)

![An amp and cab capture on TONE3000 with its Download Tone button](assets/screenshots/current/launchpad-tone-download.png)

You can also browse TONE3000 in Houston while editing a sound. [Browse TONE3000 from Houston](EFFECTS.md#browse-tone3000-from-houston)

### Copy captures and impulse responses from a computer

1. In **Files**, tap the large **NAM** or **IR** tile and choose **Transfer From Computer**.
2. Leave Artemis connected to DC power. Connect its USB-C data port to your computer using a data cable. Tap **Enable USB**.
3. Open the **ARTEMIS** drive on the computer. Unzip downloaded packs first. Copy your `.nam` files to `Imports/NAM` and cabinet responses to `Imports/IR`. WAV is a common IR format. The library also recognises `.wave`, `.aif`, `.aiff` and `.flac` impulse responses.
4. Tap **I’ve finished copying**. Eject **ARTEMIS** using your computer’s eject command, turn on **Ejected** on Artemis and tap **Finish USB transfer**. Wait for the final page before unplugging.
5. Tap **Open Houston** to complete the import, or open the **Library** button to check the files. **Awaiting import** means the file is on the board and is waiting for Houston.

![IR import guide with Discover, Prepare, Copy, Eject and Play steps](assets/screenshots/current/launchpad-ir-import.png)

### Organise captures and IRs

Tap a file to select it. Use **Rename** for one file or **Delete** for a selection. **Select** marks all current search results. If a file is already used, read the preset names before continuing. Renaming or deleting a file can leave those presets with a missing sound. When a selection includes both used and unused files, **Unused** deletes only the unused files. Use **Refresh** to read the library again.

![NAM Library listing imported pedal and amp captures](assets/screenshots/current/launchpad-nam-library.png)

![IR Library with cabinet responses and search, sorting and selection controls](assets/screenshots/current/launchpad-ir-library.png)

### Bring in backing tracks and take recordings home

Tap **Files → Tracks** for the USB guide. Connect the data cable and enable USB. The **Recordings** folder on the ARTEMIS drive contains Houston loop sessions. To back up a loop, copy its **whole folder** to your computer so its tracks and timing information stay together. For loose WAV, MP3 or FLAC samples, copy files into **Imports**, keeping them outside the NAM and IR subfolders. Houston’s recorder can also import a backing track copied to **Recordings**.

![Tracks transfer guide at the Prepare step](assets/screenshots/current/launchpad-tracks-import.png)

Finish copying, eject the drive on the computer, then confirm ejection and finish the transfer on Artemis. Use **Files → Tracks → Library** to open the **Recordings Library**. The entries identify saved samples, imported samples and Houston loops. You can search, sort and rename them. Renaming a loop changes its display name. Deleting a loop removes every track in that session. To play, record or mix audio, open the recorder in Houston. [Record a loop or play a backing track](PERFORMANCE.md#record-a-loop-or-play-a-backing-track)

![Recordings Library showing a Houston loop beside a saved sample](assets/screenshots/current/launchpad-tracks-library.png)

## Update Artemis

Save your work and keep DC power connected until the installation, restart and any required firmware update have finished. The **Updates** tile opens Wi-Fi updates. Its separate blue **USB** button starts the computer-transfer guide.

![System group with the Updates tile, its USB shortcut, Wi-Fi and System](assets/screenshots/current/launchpad-system-menu.png)

### Update over Wi-Fi

1. Connect Artemis to Wi-Fi. Open **System → Updates**, or tap the download icon at the top. Tap **Check For Updates**.
2. If a release is available, tap **Review space**. You can select older update bundles and confirm **Delete selected** to make room. Tap **Download update** and wait for verification.
3. Tap **Install update**, check the displayed release, and confirm **Install now**. The update-status panel shows progress.
4. Tap **Restart Artemis** when offered. If the new software asks for a matching firmware update, follow that prompt and wait for completion. Open **Update status** if you leave the progress screen.

![Wi-Fi update guide showing Check, Space, Download and Install](assets/screenshots/current/launchpad-updates.png)

### Update over USB

Get the signed Artemis update bundle for your hardware onto your computer. Keep its `.raucb` extension. On Artemis, open **System** and tap the blue **USB** button on the Updates tile.

The numbered strip at the bottom lets you preview each step. Tap a number or swipe across the guide to look ahead. Action buttons are dimmed in a preview. Tap the step you were on to resume the update.

1. **Space.** If the correct bundle is already on Artemis, tap **Use saved bundle** to go to Install. To copy a new one, select and delete any unwanted old bundles to make room, then tap **Continue**.

   ![Space step with a saved bundle and options to delete, use it or continue](assets/screenshots/current/launchpad-usb-update.png)

2. **Connect.** Keep Artemis on DC power. Connect the USB data cable between Artemis and your computer, then tap **Enable USB**. Wait for the **ARTEMIS** drive to appear on your computer.

   ![Preview of Connect with the USB data cable instruction and Enable USB button](assets/screenshots/current/launchpad-update-connect.png)

3. **Copy.** Copy the `.raucb` bundle into the **Updates** folder on that drive. Wait for the file copy to finish, then tap **I’ve finished copying**.

   ![Preview of Copy showing the destination for the update bundle](assets/screenshots/current/launchpad-update-copy.png)

4. **Eject.** Eject **ARTEMIS** on your computer. Back on Artemis, turn on **Ejected** and tap **Finish USB**. Wait for the update guide to show the locally available bundle.

   ![Preview of Eject with the Ejected switch and Finish USB button](assets/screenshots/current/launchpad-update-eject.png)

5. **Install.** Select the required bundle if several are listed. Tap **Install update**, check the bundle name and confirm **Install now**. Keep power connected. When offered, choose **Restart Artemis** and complete any matching firmware update.

   ![Preview of Install showing Copy a new bundle and Install update](assets/screenshots/current/launchpad-update-install.png)

## Back up and restore

Open **Files → Storage**. **Data** shows the device’s storage breakdown. Tap it to switch to **Files** and see the space on the USB transfer drive. **Empty** clears the trash after confirmation. For backups, choose **Archives**.

![Storage breakdown with free space, Archives, Reset and Empty controls](assets/screenshots/current/launchpad-storage.png)

### Make a backup you can take off the board

1. Save your work in Houston, return to Launchpad and finish any active USB transfer.
2. Choose **Files → Storage → Archives → Create**. Enter a recognisable name, tap **Create** and wait for it to appear in the Archive Library.
3. Connect the USB data cable and enable transfer using the USB icon at the top. Copy the `artemis-houston-…zip` file from the **top level** of the ARTEMIS drive to your computer.
4. The ZIP contains Houston’s saved data, including pedalboards, presets, songs, setlists and installed NAM/IR libraries. Copy **Recordings**, pending **Imports** and any other transfer-drive files you want to keep separately. Eject the drive on your computer and finish USB transfer on Artemis.

![Archive Library listing saved backups, dates and sizes](assets/screenshots/current/launchpad-archives.png)

### Replace your data or merge in another library

1. Back up the current board first. Copy an Artemis backup ZIP from your computer to the top level of **ARTEMIS**. Leave it zipped. Eject and finish the USB transfer.
2. Open **Files → Storage → Archives → Restore**. **Restore** replaces current Houston data with the archive contents. To bring in another board’s sounds alongside yours, choose **Merge** in the dialog. A merge brings in pedalboards, real pedals, presets, songs, setlists and NAM/IR libraries. Conflicting imported model filenames are adjusted so existing models are preserved.

   ![Replace Artemis Data dialog with archive selector, Merge and Check](assets/screenshots/current/launchpad-restore.png)

3. Choose the archive and tap **Check**. Review any incomplete presets listed for skipping. Their song entries will also be skipped. If **Flatten** is offered, the archive has older routes that need converting to the current Pre/Mid/Post positions.
4. Confirm **Restore**, **Merge** or **Flatten** as appropriate. Wait for completion, then open Houston and check your pedalboard, an imported preset and its song slots. Copy any separately saved recording folders or pending imports back to the transfer drive.

   ![Merge Archive after checking the selected archive, ready to cancel or confirm](assets/screenshots/current/launchpad-merge.png)

### Reset options

In **Files → Storage → Reset**, read the choice before confirming. **Houston** deletes Houston’s saved data. **Factory** also clears recordings, backups on the board, the saved TONE3000 sign-in, Wi-Fi networks, Bluetooth pairings, SSH settings and browser data, then restarts Launchpad. Copy your ZIP archive and audio files to a computer before choosing either reset.

![Reset Options offering Cancel, Houston or Factory](assets/screenshots/current/launchpad-reset-options.png)

## Device settings

Open the gear, then choose the **System** tile. You can check the Launchpad version, firmware status, CPU temperature and network information here. Use **Restart Launchpad** to reopen the launcher, **Restart** to reboot the unit, or **Shut Down** before disconnecting power. Each power action asks for confirmation.

![System settings showing shared audio buffer, hardware, network and power controls, with device addresses concealed](assets/screenshots/current/launchpad-system.png)

- **Audio** sets the shared audio buffer. **32 frames (default)** gives the shorter playing delay. **64 frames** gives the audio engine more time per block and adds a little latency. The choice also applies on future starts.
- **Hardware** shows the connection to the footswitch and MIDI hardware. **Disable UART** suspends Launchpad’s footswitch and wired MIDI control. **Enable UART** restores it. **Reflash Firmware** reapplies the current hardware firmware when required. Keep DC power connected while it runs.
- **Network & SSH** shows the device’s address. **Refresh IP** updates it after a network change. To use remote shell access, choose **Enable SSH** and enter and confirm your password. Connect from your computer using the host or IP command shown. Use **Change SSH password** or **Disable SSH** when needed. If the panel says SSH turns off after restart, enable it again for your next session.

### Calibrate the footswitch LEDs

Choose **Calibrate LEDs**. Tap one of the five LED tiles and adjust red, green and blue while watching the physical switch. For finer adjustment of a factory colour, choose **Calibrate Hardware Mix**. **White Balance** lights all five switches white so you can balance them together.

![LED Calibration editor with live colour values for each footswitch](assets/screenshots/current/launchpad-leds.png)

Use **Configurations** to load **Standard**, **All white** or a saved configuration. Enter a name if you want to recall this combination later, then tap **Save & Apply** to use it in Launchpad and Houston. **Cancel** leaves the preview and restores the saved colours. Houston’s own LED settings control what those LEDs do while you play. [Footswitches and LEDs](SETTINGS.md#footswitches-and-leds)

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Connected to venue Wi-Fi but websites don’t load | Tap **Web Sign-In** and complete the venue’s sign-in page. Try opening a site again. If the network password has changed, use **Forget**, then reconnect. |
| The computer cannot see ARTEMIS | Keep DC power connected. Use a USB data cable, enable USB in the guide and try another port. Wait for the drive to appear before copying files. |
| Libraries, updates or app launches are unavailable | If the computer owns the drive, eject **ARTEMIS** on the computer and finish USB transfer on the unit. If an update is active, reopen **Update status** and complete the indicated step. |
| A capture is downloaded but missing from a preset | Check the matching **NAM** or **IR** library for **Awaiting import**. Open Houston, classify the pack if prompted and choose the file in the appropriate amp, pedal or cab slot. After renaming a referenced file, reselect it in each affected preset and save. |
| A backing track or loop is missing | Look under **Files → Tracks → Library**. Check the folder and audio format. Restore a multitrack loop as one complete session folder. |
| An archive does not appear | Place the intact ZIP at the top level of the USB drive, eject, finish the transfer, then use **Refresh** in the Archive Library. Read **Check** results for missing files or incompatible routes before restoring. |
| A download or update failed | Check the Wi-Fi connection, sign-in and free space. Retry from the indicated step. **Update interrupted** means Artemis returned to its previous system. Keep the bundle name and the last progress message for support. |
| Houston returns to Launchpad with a crash report | Use **Save report** to keep the diagnostic file. Choose **Continue in Launchpad**, then reopen Houston. If the normal launcher cannot start repeatedly, Artemis may open its recovery terminal. Exiting it retries the launcher. |
| A footswitch stops navigating Launchpad | In **System → System**, check that UART is enabled. If using MIDI, also check the receive channel, input mode and footswitch program numbers. |

For a support request, include the software version, the exact message shown and what you were doing when it appeared. For an update problem, include the bundle name. [Artemis user manual](README.md)
