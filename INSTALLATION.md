# Installation and Usage

## 1. Before installing

Download the installation ZIP from the official GitHub Releases page.

Extract the ZIP, scan the files with your antivirus, back up important projects, save your work and close DaVinci Resolve.

## 2. Installation

Inside the extracted ZIP, you will find two folders: **Fuses** and **Templates**.

### Step 1: Install the Fuse

1. Copy the folder path below. Press **Windows + R**, paste the path into Run, and press **Enter**. Leave the destination folder open.

`%AppData%\Blackmagic Design\DaVinci Resolve\Support\Fusion\Fuses`

2. In a separate File Explorer window, open the **Fuses** folder from the extracted ZIP and copy `SoulBeatWandererVisualizer.fuse`.
3. Switch back to the destination folder and paste the file there.

### Step 2: Install the template

1. Copy the folder path below. Press **Windows + R**, paste the path into Run, and press **Enter**. Leave the destination folder open.

`%AppData%\Blackmagic Design\DaVinci Resolve\Support\Fusion\Templates`

2. In a separate File Explorer window, open the **Templates** folder from the extracted ZIP and copy the **Edit** folder.
3. Switch back to the destination **Templates** folder and paste **Edit** there. This places the `.setting` file under `Templates\Edit\Generators`.

### What if the folders do not exist?

Press Windows + R, paste the following path and press Enter:

`%AppData%\Blackmagic Design\DaVinci Resolve\Support\Fusion`

Right-click an empty area, select **New > Folder** and create the missing folder using the exact name:

- Fuses
- Templates

Then repeat the corresponding installation step.

### Step 3: Open DaVinci Resolve

1. Start DaVinci Resolve.
2. Open the Edit page.
3. Go to **Effects > Toolbox > Generators**.
4. Search for **SoulBeat Wanderer Visualizer**.

## 3. Usage

1. Add your audio to the timeline.
2. Drag SoulBeat Wanderer Visualizer onto a video track above the audio.
3. Align the start of both clips and adjust the visualizer's duration.
4. Select the visualizer clip and open the Fusion page.
5. Select the SoulBeatWandererVisualizer node and press 2 on your keyboard to display its output.
6. In the Inspector, open **Audio Setup**.
7. Browse to the original MP3 or WAV file.
8. Click **Analyze Audio**.
9. Open **Controls** and customize your visualizer.

Audio analysis may temporarily make the interface unresponsive. Changing the appearance or movement style does not require analyzing the audio again.

## 4. Audio synchronization

If you are using an excerpt from a song, adjust **Audio start (seconds)** to match its starting position in the original audio file.

Always check synchronization after trimming, moving or changing the speed of clips. The visualizer does not automatically follow timeline edits.

## 5. Troubleshooting

If the visualizer is not displaying correctly:

- Open **Workspace > Console** and check for READY or FAIL messages.
- Confirm that the selected audio file matches the audio on your timeline.
- Make sure the playhead is within the analyzed audio duration.
- Analyze the audio again if you have changed the source file.
- Check that the installation files are in their correct folders.
- Restart DaVinci Resolve.

Without valid audio data, the visualizer remains transparent.

If necessary, expand the Fusion group and select the Renderer node to access its controls.

## 6. Uninstallation

Back up your projects and close DaVinci Resolve.

Press Windows + R, paste the following path and press Enter:

`%AppData%\Blackmagic Design\DaVinci Resolve\Support\Fusion`

Open the Fuses folder and delete:

`SoulBeatWandererVisualizer.fuse`

Open the Templates folder and remove the template you installed:

- `SoulBeatWandererVisualizer.drfx`

Or, if you installed the editable template:

- `Edit\Generators\SoulBeat Wanderer Visualizer.setting`

Do not delete the folders themselves or any unrelated files.

Existing projects using the visualizer may require it to be reinstalled.

## Compatibility and limitations

- Windows 64-bit.
- Development build tested with DaVinci Resolve 21 Free.
- Other Resolve versions, Studio, macOS and Linux are untested.
- Local MP3 and supported WAV files, up to 10 minutes.
- MP4 and network-based audio files are not supported.
- WAV support includes standard PCM 16/24/32-bit and float32, mono or stereo, from 8 to 192 kHz. Extensible WAV support is unverified.
- Audio is analyzed as mono. Some stereo recordings may produce reduced responses due to phase cancellation.
- Frequency resolution may affect the accuracy of lower-frequency responses.

## Privacy

Audio is processed locally. The visualizer does not intentionally send telemetry.

After analysis, the audio file picker is cleared and only the spectrum data is retained by the analyzer for future rendering.

Avoid saving projects while an audio file path is still visible in the picker.

To share a project without the saved spectrum:

1. Open **Audio Setup**.
2. Click **Clear audio data**.
3. Save the project as a separate copy.

The visualizer will remain transparent until audio is analyzed again.

This also clears source paths from older analysis caches but does not remove timeline audio, previous project saves or backups.

## Security

The visualizer contains readable Lua source and uses native Windows libraries. No executable installers or third-party libraries are bundled.

The visualizer does not intentionally create temporary audio or image files. Network drives and paths through links or redirected folders are not supported.

Use a test project before using the visualizer in important work.

## Licence

Provided as is, without warranty, under the MIT License. See the LICENSE file for full terms.
