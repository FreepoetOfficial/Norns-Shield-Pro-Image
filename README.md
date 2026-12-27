# Norns-Shield-Pro Image

Download and flash system images for Norns-Shield-Pro. This repository contains the flashing guide; image archives are available under [Releases](https://github.com/FreepoetOfficial/Norns-Shield-Pro-Image/releases). Schematic, BOM, and Gerber files are in [Norns-Shield-Pro](https://github.com/FreepoetOfficial/Norns-Shield-Pro).

## Where to buy

Available from the FREEPOET store:

- [Norns Shield Pro](https://freepoet.co.uk/products/norns-xl-pro)

## Before you start

- Back up any files, scripts, and settings you want to keep from your existing card. **Flashing erases all data on the selected target drive.**
- Confirm that the image supports your exact hardware revision. Supported board models and revisions are not yet documented here; contact [support](mailto:info@freepoet.co.uk) if you are unsure.
- Prepare an SD card, a compatible card reader, and a computer with enough free space for both the downloaded archive and its extracted image.
- The minimum card capacity and extracted image sizes have not yet been documented. The compressed download size below is **not** the required card capacity. Check the extracted image size before flashing; the card's actual capacity must accommodate it.
- Install [balenaEtcher](https://etcher.balena.io/) and an extractor that supports `.7z`. [7-Zip](https://www.7-zip.org/download.html) provides a Windows app and command-line downloads for macOS and Linux.

## 1. Choose and download an image

The following assets were checked against [release `v-20251216`](https://github.com/FreepoetOfficial/Norns-Shield-Pro-Image/releases/tag/v-20251216) on **2026-10-08**. Sizes are compressed archive sizes in bytes.

| Download | Archive size (bytes) | Version information |
| --- | ---: | --- |
| [shieldPro202512.7z](https://github.com/FreepoetOfficial/Norns-Shield-Pro-Image/releases/download/v-20251216/shieldPro202512.7z) | 1,527,146,315 | Base image, described in the original guide as without preloaded scripts. |
| [shieldPro202512_scriptloaded.7z](https://github.com/FreepoetOfficial/Norns-Shield-Pro-Image/releases/download/v-20251216/shieldPro202512_scriptloaded.7z) | 1,738,342,105 | Image with preloaded scripts. The script list and versions are not yet documented. |
| [shieldPro_20260429_lenovo.7z](https://github.com/FreepoetOfficial/Norns-Shield-Pro-Image/releases/download/v-20251216/shieldPro_20260429_lenovo.7z) | 1,533,734,725 | Additional variant. Its purpose and hardware compatibility are not yet documented; confirm with support before choosing it. |

Choose a `.7z` asset. GitHub's **Source code (zip)** and **Source code (tar.gz)** downloads contain this repository's files, not a flashable system image. Do not infer compatibility or a recommended upgrade from a filename or date alone.

For future releases, check the [Releases page](https://github.com/FreepoetOfficial/Norns-Shield-Pro-Image/releases) and use the checksums supplied for that release.

## 2. Verify your download

[SHA256SUMS](checksums/v-20251216/SHA256SUMS) records the SHA-256 digests reported by GitHub for the three archives above on 2026-10-08. These values were copied from release metadata, not independently calculated from downloaded images. They apply to the **compressed `.7z` files**, not the extracted images.

Open a terminal in the folder containing your download and run the command for your system. Replace the example filename if you chose a different variant.

**Windows PowerShell:**

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\shieldPro202512.7z
```

**macOS:**

```sh
shasum -a 256 shieldPro202512.7z
```

**Linux:**

```sh
sha256sum shieldPro202512.7z
```

Compare the complete 64-character result with the entry for the **same filename** in `SHA256SUMS`; uppercase and lowercase hex letters are equivalent. If they differ, do not flash the file. Download it again and recheck. If the mismatch persists, contact support with the release, filename, and both hashes.

## 3. Extract the archive

1. Extract the downloaded `.7z` file with a compatible extractor.
2. Wait for extraction to finish without errors. Keep enough free disk space for the archive and extracted contents at the same time.
3. Locate the extracted disk image and check its size against your SD card's actual capacity. If extraction produces no recognizable disk image or several unclear candidates, contact support before proceeding.

## 4. Flash the SD card

1. Open balenaEtcher.
2. Click **Flash from file** and select the extracted disk image.
3. Insert the SD card into your reader and connect it to your computer.
4. Click **Select target**. Check the device name and capacity carefully to confirm you selected the intended SD card. Disconnect unrelated removable drives if that makes identification easier.
5. Confirm your backup is complete, then click **Flash**. Allow the system permission prompt if requested.
6. Wait for both writing and validation to finish successfully. Do not remove the card or disconnect power during either stage. A failed validation means the card is not ready to use.
7. Safely eject the card if Etcher has not already ejected it. If your computer asks to format the flashed card, cancel the prompt.

![Example of balenaEtcher's file, target, and flash controls; appearance varies by version](./pics/image-2.png)

## 5. Start the device

1. With the Norns-Shield-Pro powered off, insert the flashed card.
2. Connect the power supply specified for your hardware and turn the device on.
3. Observe the display and any status indicators. This repository does not yet document an expected first-boot duration or startup screen, so it cannot provide a timed pass/fail criterion.
4. Once the interface is available, check the display and controls, then test audio at a low listening level. For the script-loaded image, check the installed script list in the device interface.
5. Follow your device's normal shutdown procedure before removing the card or disconnecting power.

Successful Etcher validation checks the write operation; it does not establish compatibility with your hardware. Network setup, login details, and image-specific first-boot configuration still need to be documented by the maintainer.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Unsure which image to choose | Send support your exact board model/revision and intended filename. The `lenovo` variant currently has no documented compatibility information. |
| Checksum mismatch | Confirm the filename and release, then download again. Do not flash an archive whose checksum does not match. |
| Extraction fails | Check the archive checksum, available disk space, and whether the extractor supports `.7z`. Save the exact error message. |
| Image does not fit on the card | Compare the extracted image's size with the card's actual capacity. Use a card with sufficient capacity; the archive size is not a sizing guide. |
| Etcher cannot find the card | Reconnect the reader and check that the computer detects it. Try another USB port or reader. |
| Writing or validation fails | Record the error, verify the archive checksum, and retry with another reader, USB port, or card. See the [Etcher troubleshooting FAQ](https://etcher.balena.io/). |
| Computer asks to format the flashed card | Cancel the prompt; formatting would modify the flashed image. Safely eject the card. |
| Device does not start or shows an error | Check the selected image's compatibility, the hardware's power requirements, and whether Etcher validation passed. Record the display/indicator behavior and elapsed time for support. |

## Get help

[Open an issue](https://github.com/FreepoetOfficial/Norns-Shield-Pro-Image/issues/new?template=flashing-problem.md) or email [info@freepoet.co.uk](mailto:info@freepoet.co.uk). Include:

- Hardware model/revision and power supply specifications.
- Release tag, exact archive filename, and checksum verification result.
- SD card capacity/model, card reader, computer OS, and Etcher version.
- The step that failed, exact error text, and troubleshooting already attempted.
- For startup problems, display/indicator behavior and how long you waited.

Remove passwords, Wi-Fi credentials, and other personal information from logs and screenshots before sharing.

## Maintaining releases

See the [release checklist and notes template](docs/RELEASING.md) for documenting hardware support, image contents, checksums, and validation results.
