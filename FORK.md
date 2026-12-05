# rhtenhove/opendeck-akp05

A fork of [ambiso/opendeck-akp05](https://github.com/ambiso/opendeck-akp05)
that follows upstream `main` and adds one deviation, for a Mars Gaming MSD-Pro
(Mirabox N4) driven by [a patched OpenDeck](https://github.com/rhtenhove/OpenDeck).

## Keeping up with upstream

`.github/workflows/sync-upstream.yml` runs daily (and on demand): it merges
upstream `main` into this `main`, runs upstream's own checks
(`nix flake check`: build, tests, rustfmt, clippy, audit), pushes, and then
publishes the `rolling` release (`fork-release.yml`). A merge conflict or a
failed check fails the run, which GitHub reports by email; merge by hand then.
Merges, never rebases, so `main` is never force-pushed.

One case always needs a hand: the workflow token may not push changes to files
under `.github/workflows/`, so an upstream commit that touches upstream's own
workflow fails the push. Merge that one locally and push it yourself.

The `rolling` release holds `opendeck-akp05.plugin.zip`, built from the head
of `main` for Linux, Windows and macOS, the same way upstream packages its
releases. Its download URL never changes:
`https://github.com/rhtenhove/opendeck-akp05/releases/download/rolling/opendeck-akp05.plugin.zip`.

## Deviation 1: raw JPEG pass-through for keys

Upstream decodes every key image, resizes it, rotates it 180 degrees and
encodes it again at JPEG quality 90 before writing it to the panel. That costs
little per image, but adds up for a key animated at 30 frames a second.

A key JPEG whose first segment after SOI is a comment (`FF FE`) holding exactly
`akp05-raw` is taken to be the panel's image already -- baseline JPEG, the
key's native size (112x112 on the N4), rotated as the panel draws it -- and is
written as it is, with the comment cut out. Tagged images over 10,209 bytes
(the largest the MSD-Pro's buffer was measured to draw whole) are refused,
not re-encoded: they are pre-rotated, so the normal path would draw them
upside down. Untagged images take the normal path, unchanged.

The tag sits inside the JPEG rather than in the data URL because OpenDeck's
pass-through only forwards URLs that start exactly `data:image/jpeg;base64,`.

At device start the plugin logs `Raw JPEG pass-through on: keys tagged
akp05-raw go out untouched`. Besides saying so, that line is how a sender can
tell from the binary that the deviation is in: the tag comparison compiles to
immediates, so the log line is the only copy of the string.

Measured with the MSD-Pro's Stay Awake key fading at 30 fps: the whole
pipeline went from about 7.4% to about 2% of a core.

Code: `raw_tagged`, `strip_raw_tag` and their use in `handle_set_image`, in
`src/device.rs`, marked `LOCAL PATCH (raw-jpeg)`.
