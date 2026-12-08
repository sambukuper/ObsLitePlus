# Security policy

## Reporting a vulnerability

Report vulnerabilities privately through
[GitHub private vulnerability reporting](https://github.com/sambukuper/ObsLitePlus/security/advisories/new).
**Do not open a public issue.**

Please include the obs-lite-plus version (or commit), your Windows version,
the steps to reproduce and what an attacker gains. obs-lite-plus is maintained by one person on
a best-effort basis, so there is no guaranteed response time; you will get an answer in the
advisory thread.

## Supported versions

Only the latest release receives fixes.

## Scope

obs-lite-plus is a local desktop application. On Windows it runs with the privileges of the user who
starts it. The portable zip needs no installation; the MSI installs for the current user under
`%LOCALAPPDATA%\Programs\ObsLitePlus`, with a Start menu shortcut and an optional desktop shortcut.
When notifications are enabled, the app also registers its notification identity under `HKCU`.
While push-to-talk is set to a key alone (Ctrl, Alt, Shift or Caps Lock), Windows sends the app every key going
down or up (raw input); it looks only at that key and keeps nothing.

The optional start-up update check makes an HTTPS request to `api.github.com` for the latest
release (Settings › General turns it off). On Windows, *File › Check for updates…* also makes
that request when the user asks, independently of the start-up preference. The notice links to
the website. An installed copy also offers *Update now*: only when the user asks, it downloads the release's MSI from GitHub,
checks its SHA-256 against the digest in the API response, and runs it after ObsLitePlus closes.
The portable copy links to the download page instead.

It reads settings from `%APPDATA%\obs-lite-plus\settings.json`, or a `settings.json` next to the
executable for a portable copy, and reads the update response. It writes MP4 and PNG files to
the folder chosen in Settings; *File › Export Settings* also writes settings to a user-chosen
file. At start-up it repairs the last recording named in `settings.json` if it was cut short:
it reads and rewrites that file, and may shorten it.

In scope:

- Code in this repository and the release files published on its Releases page.
- A crafted `settings.json` that causes memory corruption or code execution.
- A crafted MP4 at the last recording's path that causes memory corruption when it is repaired.
- Recording something other than the selected source, recording after *Stop Recording*, or
  writing recordings or settings anywhere other than the configured paths.
- Release files whose signature or checksum does not match, or problems in the CI workflows that
  could let someone alter a release build.

Out of scope:

- An attacker who can already run code as the same user or as an administrator: they can read
  recordings and settings directly.
- That recordings are unencrypted files containing whatever was on screen; that is what the program
  is for.
- Bugs in Windows, GPU drivers or third-party crates,
  unless obs-lite-plus uses them incorrectly. Report those upstream; tell us if obs-lite-plus needs to update
  or work around them.

## Audit status

obs-lite-plus has not been audited. Most of the code was written with an AI coding assistant and has had
no independent review. It uses `unsafe` Rust to call Windows APIs directly (Direct3D 11, Media
Foundation, COM and a few Win32 functions), all in `src/win/`. Dependencies are
checked for RustSec advisories and licenses with `cargo deny` on every pull request.
