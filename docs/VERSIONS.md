# Release history

## v0.5.1

ssbu-desync-detector v0.5.1 (2026-11-18) records how an online match ended for players investigating a disconnect.

### What you need

| Thing | Upstream | Our fork | What the fork changes |
| --- | --- | --- | --- |
| Switch firmware | [23.5.0](https://en-americas-support.nintendo.com/app/answers/detail/a_id/22525) | — | — |
| Super Smash Bros. Ultimate | 13.0.5 | — | — |
| Atmosphère | [1.12.2](https://github.com/Atmosphere-NX/Atmosphere/releases/latest) | [RO cleanup](https://git.syntaxbyexample.com/intpa/atmosphere-ro-cleanup-p1) | Cleans up after a plugin fails to load. |
| Skyline | [latest](https://github.com/skyline-dev/skyline/releases/latest) | [Skyline](https://git.syntaxbyexample.com/intpa/skyline) | Protects the log queue when multiple threads write at once. |

### Install

1. Fully close Smash. In Eden, use its `sdmc` folder for `sd:/`.
2. Download [libssbu_desync_detector.nro](https://git.syntaxbyexample.com/intpa/ssbu-desync-detector/releases/download/v0.5.1/libssbu_desync_detector.nro) and copy it to `sd:/atmosphere/contents/01006A800016E000/romfs/skyline/plugins/libssbu_desync_detector.nro`.
3. Keep `manifest.json` and `SHA256SUMS.txt` on your computer if you want to verify the download.

**Update.** Replace the existing NRO. Keep recordings in `sd:/ultimate/ssbu-desync-detector/`.

**Uninstall.** Remove the NRO. Your saved recordings remain in `sd:/ultimate/ssbu-desync-detector/`.

### What changed

| Change | Guide |
| --- | --- |
| Record each stock loss and mark self-destructs separately. | [Details](https://git.syntaxbyexample.com/intpa/ssbu-desync-detector/src/tag/v0.5.1/docs/MATCH-TELEMETRY.md) |
| Count both in the session summary. | [Details](https://git.syntaxbyexample.com/intpa/ssbu-desync-detector/src/tag/v0.5.1/docs/MATCH-TELEMETRY.md) |

### Tested on

**Hardware tested:** The release ran on a Nintendo Switch across four boots in an 8.5-hour session on December 5, 2026, with no crash or hang.

<details>
<summary>Test results</summary>

| Feature | Hardware | Eden |
| --- | --- | --- |
| Quickplay stock losses and self-destructs | no | yes |

Local wireless stock tracking has no recorded test.

</details>

#[Guide](https://git.syntaxbyexample.com/intpa/ssbu-desync-detector/src/tag/v0.5.1/docs/MATCH-TELEMETRY.md)

## v0.4.0

ssbu-desync-detector v0.4.0 (2026-11-07) records how an online match ended for players investigating a disconnect.

### What you need

| Thing | Upstream | Our fork | What the fork changes |
| --- | --- | --- | --- |
| Switch firmware | [latest](https://en-americas-support.nintendo.com/app/answers/detail/a_id/22525) | — | — |
| Super Smash Bros. Ultimate | 13.0.5 | — | — |
| Atmosphère | [latest](https://github.com/Atmosphere-NX/Atmosphere/releases/latest) | [RO cleanup](https://git.syntaxbyexample.com/intpa/atmosphere-ro-cleanup-p1) | Cleans up after a plugin fails to load. |
| Skyline | [latest](https://github.com/skyline-dev/skyline/releases/latest) | [Skyline](https://git.syntaxbyexample.com/intpa/skyline) | Protects the log queue when multiple threads write at once. |

### Install

1. Fully close Smash. In Eden, use its `sdmc` folder for `sd:/`.
2. Extract [ssbu-desync-detector-v0.4.0-sd.zip](https://git.syntaxbyexample.com/intpa/ssbu-desync-detector/releases/download/v0.4.0/ssbu-desync-detector-v0.4.0-sd.zip) to the SD card root. The plugin goes to `sd:/atmosphere/contents/01006A800016E000/romfs/skyline/plugins/libssbu_desync_detector.nro`.
3. The ZIP’s `sd:/SSBU-DESYNC-DETECTOR-README.txt` is for reference. The standalone NRO duplicates the ZIP’s plugin.
4. Keep `manifest.json` and `SHA256SUMS.txt` on your computer if you want to verify the download.

**Update.** Replace the existing NRO. Keep recordings in `sd:/ultimate/ssbu-desync-detector/`.

**Uninstall.** Remove the NRO. Your saved recordings remain in `sd:/ultimate/ssbu-desync-detector/`.

### What changed

| Change | Guide |
| --- | --- |
| Record the game’s fault code when its frame-stop countdown starts. | [Details](https://git.syntaxbyexample.com/intpa/ssbu-desync-detector/src/tag/v0.4.0/README.md) |
| Add a known reason to English cancellation and reconnect notices. | [Details](https://git.syntaxbyexample.com/intpa/ssbu-desync-detector/src/tag/v0.4.0/README.md) |

### Tested on

| Feature | Hardware | Eden |
| --- | --- | --- |
| Fault code and “Canceled.” notice | no | yes |
| Reconnect warning | no | no |

### Known limits

Notices keep their original wording when the detector has no verdict. [Guide](https://git.syntaxbyexample.com/intpa/ssbu-desync-detector/src/tag/v0.4.0/README.md)

## v0.3.0

ssbu-desync-detector v0.3.0 (2026-11-06) records how an online match ended for players investigating a disconnect.

### What you need

| Thing | Upstream | Our fork | What the fork changes |
| --- | --- | --- | --- |
| Switch firmware | [latest](https://en-americas-support.nintendo.com/app/answers/detail/a_id/22525) | — | — |
| Super Smash Bros. Ultimate | 13.0.5 | — | — |
| Atmosphère | [latest](https://github.com/Atmosphere-NX/Atmosphere/releases/latest) | [RO cleanup](https://git.syntaxbyexample.com/intpa/atmosphere-ro-cleanup-p1) | Cleans up after a plugin fails to load. |
| Skyline | [latest](https://github.com/skyline-dev/skyline/releases/latest) | [Skyline](https://git.syntaxbyexample.com/intpa/skyline) | Protects the log queue when multiple threads write at once. |

### Install

1. Fully close Smash. In Eden, use its `sdmc` folder for `sd:/`.
2. Extract [ssbu-desync-detector-v0.3.0-sd.zip](https://git.syntaxbyexample.com/intpa/ssbu-desync-detector/releases/download/v0.3.0/ssbu-desync-detector-v0.3.0-sd.zip) to the SD card root. The plugin goes to `sd:/atmosphere/contents/01006A800016E000/romfs/skyline/plugins/libssbu_desync_detector.nro`.
3. The ZIP’s `sd:/SSBU-DESYNC-DETECTOR-README.txt` is for reference. The standalone NRO duplicates the ZIP’s plugin.
4. Keep `manifest.json` and `SHA256SUMS.txt` on your computer if you want to verify the download.

**Update.** Replace the existing NRO. Keep recordings in `sd:/ultimate/ssbu-desync-detector/`.

**Uninstall.** Remove the NRO. Your saved recordings remain in `sd:/ultimate/ssbu-desync-detector/`.

### What changed

| Change | Guide |
| --- | --- |
| Add the detected reason to English connection-error dialogs. | [Details](https://git.syntaxbyexample.com/intpa/ssbu-desync-detector/src/tag/v0.3.0/README.md) |
| Log network state and frame activity around disconnects. | [Details](https://git.syntaxbyexample.com/intpa/ssbu-desync-detector/src/tag/v0.3.0/README.md) |

### Tested on

| Feature | Hardware | Eden |
| --- | --- | --- |
| Forced-desync dialog and subsequent normal match | no | yes |

### Known limits

System error applets and other languages are outside the dialog change. [Guide](https://git.syntaxbyexample.com/intpa/ssbu-desync-detector/src/tag/v0.3.0/README.md)

## v0.2.0

ssbu-desync-detector v0.2.0 (2026-10-30) records how an online match ended for players investigating a disconnect.

### What you need

| Thing | Upstream | Our fork | What the fork changes |
| --- | --- | --- | --- |
| Switch firmware | [latest](https://en-americas-support.nintendo.com/app/answers/detail/a_id/22525) | — | — |
| Super Smash Bros. Ultimate | 13.0.5 | — | — |
| Atmosphère | [latest](https://github.com/Atmosphere-NX/Atmosphere/releases/latest) | [RO cleanup](https://git.syntaxbyexample.com/intpa/atmosphere-ro-cleanup-p1) | Cleans up after a plugin fails to load. |
| Skyline | [latest](https://github.com/skyline-dev/skyline/releases/latest) | [Skyline](https://git.syntaxbyexample.com/intpa/skyline) | Protects the log queue when multiple threads write at once. |

### Install

1. Fully close Smash. In Eden, use its `sdmc` folder for `sd:/`.
2. Extract [ssbu-desync-detector-v0.2.0-sd.zip](https://git.syntaxbyexample.com/intpa/ssbu-desync-detector/releases/download/v0.2.0/ssbu-desync-detector-v0.2.0-sd.zip) to the SD card root. The plugin goes to `sd:/atmosphere/contents/01006A800016E000/romfs/skyline/plugins/libssbu_desync_detector.nro`.
3. The ZIP’s `sd:/SSBU-DESYNC-DETECTOR-README.txt` is for reference. The standalone NRO duplicates the ZIP’s plugin.
4. Keep `manifest.json` and `SHA256SUMS.txt` on your computer if you want to verify the download.

**Update.** Replace the existing NRO. Keep recordings in `sd:/ultimate/ssbu-desync-detector/`.

**Uninstall.** Remove the NRO. Your saved recordings remain in `sd:/ultimate/ssbu-desync-detector/`.

### What changed

| Change | Guide |
| --- | --- |
| Reduce plugin memory use from 552 KiB to 124 KiB. | [Details](https://git.syntaxbyexample.com/intpa/ssbu-desync-detector/src/tag/v0.2.0/README.md) |

### Tested on

| Feature | Hardware | Eden |
| --- | --- | --- |
| Plugin load and offline match | no | yes |
| Online desync with this release | no | no |

### Known limits

The online replay check used an earlier build. [Guide](https://git.syntaxbyexample.com/intpa/ssbu-desync-detector/src/tag/v0.2.0/README.md)

## v0.1.0

ssbu-desync-detector v0.1.0 (2026-10-29) records how an online match ended for players investigating a disconnect.

### What you need

| Thing | Upstream | Our fork | What the fork changes |
| --- | --- | --- | --- |
| Switch firmware | [latest](https://en-americas-support.nintendo.com/app/answers/detail/a_id/22525) | — | — |
| Super Smash Bros. Ultimate | 13.0.5 | — | — |
| Atmosphère | [latest](https://github.com/Atmosphere-NX/Atmosphere/releases/latest) | [RO cleanup](https://git.syntaxbyexample.com/intpa/atmosphere-ro-cleanup-p1) | Cleans up after a plugin fails to load. |
| Skyline | [latest](https://github.com/skyline-dev/skyline/releases/latest) | [Skyline](https://git.syntaxbyexample.com/intpa/skyline) | Protects the log queue when multiple threads write at once. |

### Install

1. Fully close Smash. In Eden, use its `sdmc` folder for `sd:/`.
2. Extract [ssbu-desync-detector-v0.1.0-sd.zip](https://git.syntaxbyexample.com/intpa/ssbu-desync-detector/releases/download/v0.1.0/ssbu-desync-detector-v0.1.0-sd.zip) to the SD card root. The plugin goes to `sd:/atmosphere/contents/01006A800016E000/romfs/skyline/plugins/libssbu_desync_detector.nro`.
3. The ZIP’s `sd:/SSBU-DESYNC-DETECTOR-README.txt` is for reference. The standalone NRO duplicates the ZIP’s plugin.
4. Keep `manifest.json` and `SHA256SUMS.txt` on your computer if you want to verify the download.

**Update.** Replace the existing NRO. Keep recordings in `sd:/ultimate/ssbu-desync-detector/`.

**Uninstall.** Remove the NRO. Your saved recordings remain in `sd:/ultimate/ssbu-desync-detector/`.

### What changed

| Change | Guide |
| --- | --- |
| Save the desync frame and recording for replay in an unmodded game. | [Details](https://git.syntaxbyexample.com/intpa/ssbu-desync-detector/src/tag/v0.1.0/docs/EDEN-PROOF.md) |

### Tested on

| Feature | Hardware | Eden |
| --- | --- | --- |
| Forced desync and replay using earlier test build | no | yes |

### Known limits

A recording from just one console can leave the verdict inconclusive. [Guide](https://git.syntaxbyexample.com/intpa/ssbu-desync-detector/src/tag/v0.1.0/docs/EDEN-PROOF.md)
