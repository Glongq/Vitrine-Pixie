# Build Vitrine 1.0.0-beta.22 + Pixie 1.5

This repository is a source overlay: one patch for Vitrine plus a copy of the Pixie sources it carries. Spotify
binaries and the full Vitrine checkout are not included. You need your own **decrypted** Spotify IPA.

## Which route do I want?

| Want | Route |
| --- | --- |
| An IPA without a Mac | **A — GitHub Actions** |
| An IPA built on your own Mac | **B — local build** |

Both routes give an unsigned IPA. Sign and install it with your usual tool (LiveContainer, SideStore, AltStore or
your own signer). No build command installs anything on a phone.

## Prepare the patched Vitrine source

```sh
git clone https://github.com/Glongq/Vitrine-Pixie.git
git clone https://github.com/My-Name-Is-Jeff/vitrine.git
cd vitrine
git checkout 3af48ad
git apply --check ../Vitrine-Pixie/patches/vitrine-pixie.patch
git apply ../Vitrine-Pixie/patches/vitrine-pixie.patch
```

Commit `3af48ad` is the Vitrine 1.0.0-beta.22 release. The patch updates Vitrine's built-in Pixie
(`vendor/vitrine-pixie/NativeDownloads`) to 1.5 and adds the Vitrine side: offline lyrics for Pixie's Lyrics page,
the player's lyrics offline, and the build without a target profile. `NativeDownloads/` in this repository is the
same Pixie source after the patch, for reading.

## Route A — GitHub Actions

1. Fork this repository on GitHub.
2. In your fork open **Actions → Pixie 1.5 — Vitrine 1.0.0-beta.22 → Run workflow**.
3. Paste a direct HTTPS link to your decrypted Spotify IPA and run it. The run checks out Vitrine `3af48ad`,
   applies the patch and runs `make release PIXIE=1`.
4. Download the IPA from the run's artifacts (or from filebin, if you chose it).

The same works from a fork of Vitrine itself: push the patched source to it and run its own
**Build IPA from your own Spotify IPA** with **Build in Pixie** ticked.

## Route B — on a Mac

Requires macOS with full Xcode, Python 3 and Theos. Set up Theos as Vitrine's README says. Then, in the patched
`vitrine` folder:

```sh
make release PIXIE=1 IPA=/path/to/Spotify.ipa
```

This runs `scripts/pipeline.sh <ipa> --no-flex --pixie`. The IPA is written to `out/`. A path to the IPA that
contains spaces breaks the Makefile; use a path without spaces (a symlink works).

## What the build does with your Spotify version

- **A version with a Pixie profile** (9.2.2, 9.2.4, 9.2.6; found by `tools/select_target.py` and discovery):
  every patch is applied, audio export included.
- **A version without one** (for example 9.2.8): the log says
  `no Pixie target profile for Spotify <version> … Pixie will be built by code shape, without export`, and the build
  goes on with only the patches found by code shape:
  - **restriction guard** (`tools/patch_restriction_guard.py`): a trampoline in front of the one function whose
    prologue has the restriction setter's shape keeps the track limit at 10,000;
  - **offline key request** (`tools/patch_key_request_shape.py`): `mov w2, #1` becomes `mov w2, #0` at the call
    site of a code window listed in `tools/key_request_shapes.json`;
  - **Offline access and Offline Backup defaults**;
  - **offline lyrics** (`tools/patch_lyrics_offline_cache.py`).

  A shape that is not found skips only its own patch and prints a `::warning::` line. At launch Pixie turns on only
  if the running Spotify is the executable the build patched (its UUID and the patched key request).

The build prints a JSON report. Check `"generic"` (true for a build without a profile) and that `"applied"` is
`true` for the patches you expect.

## Supporting a new Spotify version

Usually nothing needs to change: build it and read the log.

1. If every patch applied, you are done.
2. If the key request patch was skipped, the window around the `mov w2, #1` key request call moved. Find it in a
   disassembler and add an entry to `NativeDownloads/tools/key_request_shapes.json` (`window_original`,
   `call_site_delta`, `first_seen`).
3. Audio export needs a full profile with every export site checked by hand. Vitrine's
   [docs/pixie.md](https://github.com/My-Name-Is-Jeff/vitrine/blob/main/docs/pixie.md) describes that flow.

## Tests

From the patched `vitrine` folder:

```sh
python3 vendor/vitrine-pixie/NativeDownloads/tools/test.py
python3 scripts/check-languages.py tweak/Sources
```

A passing build and tests do not prove the result works on a phone; only running it does.

## What not to do

- Do not edit generated headers (`src/Generated/…`) by hand.
- Do not edit a `targets/*.json` and expect new addresses to be found; they have to be checked again.
- Do not bundle a certificate or account data with an IPA.

Older builds (Vitrine beta 16 / Spotify 9.1.90 / Pixie 1.3 and 1.4) are in Git history and in
[BUILD-pixie-v1.3.md](BUILD-pixie-v1.3.md).
