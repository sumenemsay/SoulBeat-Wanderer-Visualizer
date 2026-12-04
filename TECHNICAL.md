# Technical notes

The Fuse registers `SoulBeatWandererVisualizer` as a Fusion source tool; the generator group references that identifier. The visible name is SoulBeat Wanderer Visualizer. The `.setting` is the editable template source. The release `.drfx` is a ZIP containing `Edit/Generators/SoulBeat Wanderer Visualizer.setting`.

Audio is read only when Analyze Audio is invoked. The Fuse clears the file picker before decoding and checks the Windows drive type and path components to reject network drives and reparse points. A bounded PCM ring feeds 4096-sample Hann FFT windows. The analyzer produces 60 spectra/s across 64 logarithmically spaced bands. The hidden Text input stores the SBWV2 format marker, duration and hex spectrum. **Clear audio data** removes the picker value and the saved spectrum from the current node. Older SBWV1 caches retain their original format until cleared or replaced by reanalysis. Rendering interpolates the cached spectrum and draws a compound vector shape on one RGBA image.

Audio alignment uses composition frame rate and GlobalStart with a user-specified source offset. Audio above 600 seconds is rejected. WAV parsing accepts supported PCM and float32 RIFF encodings; the native Windows decoder requests 16-bit PCM mono/stereo output. No third-party code or binaries are intentionally included; Microsoft API reference: https://learn.microsoft.com/en-us/windows/win32/medfound/tutorial--decoding-audio . A source inspection is not a full legal or security audit.

The release uses the `SoulBeatWandererVisualizer` tool identifier. Projects made with earlier development tool identifiers require a new generator instance.
