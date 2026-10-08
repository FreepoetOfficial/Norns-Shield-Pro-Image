# Publishing image releases

Use this checklist when preparing an image release. Record observed results; do not mark hardware or features as tested without checking them.

## Information still needed for the existing images

The assets under `v-20251216` have published filenames, compressed sizes, and GitHub-provided SHA-256 digests. The following details still require maintainer confirmation:

- Supported board models and revisions for each image, particularly `shieldPro_20260429_lenovo.7z`.
- Extracted image filename and size in bytes, minimum card capacity, and any partition expansion requirements.
- Base operating system and Norns software versions, upstream sources, build instructions or build repository, and local modifications.
- Preloaded script names, versions, sources, and applicable license notices.
- First-boot behavior, approximate observed duration, network setup, and login/configuration instructions where applicable.
- Hardware test results, known issues, and upgrade/backup guidance.

The checksums in this repository were transcribed from GitHub release metadata on 2026-10-08. No image download, extraction, or hardware test was performed as part of that documentation update.

## Release checklist

- [ ] Give each variant a clear purpose and list its supported hardware revisions.
- [ ] Record component versions, upstream sources, build steps, and image customizations. Link to another build repository if appropriate.
- [ ] Document the scripts included in each variant and preserve applicable license notices.
- [ ] Review the image for personal files, saved Wi-Fi credentials, tokens, and private keys before distribution.
- [ ] Extract each final archive and record the image filename and exact size. Record a tested card capacity and any first-boot expansion behavior.
- [ ] Calculate SHA-256 checksums from the final `.7z` archives. Publish `SHA256SUMS` beside the assets and keep a copy under `checksums/<release-tag>/`.
- [ ] Download the uploaded archives and verify their checksums against the locally calculated values.
- [ ] Flash each variant, complete write validation, and test boot, display, controls, audio, and any advertised network/script functionality on its listed hardware.
- [ ] Record hardware revisions, card models, test dates, results, and limitations.
- [ ] Add release notes using the template below; replace every placeholder with a confirmed value or an explicit unknown.
- [ ] Update the README download table, checksum link, and instructions together. Keep old release checksum files for users of older versions.
- [ ] Prefer a new release tag for updated images so users can distinguish versions. If correcting an existing asset, explain the change and update its checksum and documentation together.

## Release notes template

Copy and complete this template in the GitHub release description:

```markdown
## Changes

- <User-visible changes compared with the previous release>

## Choose an image

| Archive | Intended use | Supported hardware | Preloaded scripts |
| --- | --- | --- | --- |
| <filename.7z> | <purpose> | <models and revisions> | <list or manifest link> |

## Requirements and first boot

- Extracted image: <filename and exact size in bytes>
- SD card: <minimum capacity and tested cards>
- Power supply: <requirements or hardware documentation link>
- First boot: <expected screen, observed duration, and setup steps>
- Storage expansion: <automatic/manual/not required, with instructions>
- Network and login: <applicable configuration instructions>
- Upgrade and backup: <what to preserve and whether a fresh flash is required>

## Image contents and sources

- Base OS and Norns version: <versions>
- Build source and instructions: <repository, commit, and instructions>
- Customizations and scripts: <versions and source links>
- Licenses and notices: <locations or links>

## Validation

- Hardware and test date: <details>
- Flash validation, boot, controls, display, and audio: <results>
- Network and preloaded scripts: <results or not tested>
- Known issues: <limitations and workarounds>

## Download verification

Download SHA256SUMS from this release and compare the SHA-256 value
for your compressed .7z archive before extracting and flashing it.
```
