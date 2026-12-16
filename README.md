# Ghosted

Drifting double-tracking ghosts, from ADT to slapback: a VST3 and CLAP plugin

<img src="docs/ghosted.png" width="434" alt="Ghosted, a vintage walnut and cream bakelite radio with an amber dial full of ghosts, a brass Ghosted badge in a puffy font on the speaker grille, a brass Distance tuning knob, 2 and 4 ghost band keys, and Blend, Drift and Spook knobs, and a chrome footswitch under an amber pilot lamp">

For guitar, vocals or anything else, on macOS and Windows. It adds two
or four delayed copies of the input that wander in time like extra
takes, from tight ADT out to Abbey Road-style slapback.

## How it works

1. The input is summed to mono and fed to four delay lines: a tight and
   a loose voice on each side. In 2-voice mode only the tight pair
   plays, hard left and right.
2. Each voice's delay time drifts with smoothed random motion, which
   also bends its pitch a little, like a second take that isn't quite
   in time.
3. A transient detector catches pick attacks and kicks each voice early
   or late for a moment, so the ghosts don't land exactly together.
4. Each voice has its own band-pass EQ, so the copies sound like
   different takes rather than the same one repeated.

Knob moves glide, and fast Distance changes dip the pitch like tape
instead of clicking.

## Controls

| Control | Range | What it does |
|---|---|---|
| Blend | 0–100% | Mixes the ghosts with the dry signal: the dry turns down as the ghosts come up |
| Distance | 5–150 ms | Base delay. Under about 40 ms it thickens like double tracking; above 80 ms it's a slapback |
| Drift | 0–100% | How far (up to 32 ms) and how fast (0.1–0.9 Hz) the ghosts wander, and how far the loose pair strays from the tight pair |
| Spook | 0–100% | How far (up to 20 ms) and how long (15–165 ms) each pick attack pushes the ghosts early or late |
| Voices | 2 / 4 | 2: the tight pair, hard left and right. 4: adds a loose, later voice on each side |
| Stomp | On / Off | The footswitch. Off fades the ghosts out and leaves the dry signal untouched |

Drag a knob up or down (hold Shift for fine moves), scroll, or use the
arrow keys. Double-click a knob to reset it. Click the footswitch to
turn the ghosts on and off; the pilot lamp shows which.

## Tips

- For classic ADT, keep Distance under 30 ms and Blend around 50%.
- For a '50s slapback on a vocal or a rockabilly guitar, set Voices to 2,
  Distance to 90–130 ms, and Drift low.
- Turn Spook down on strummed parts, where every strum is a transient
  and the ghosts never settle.

## Installing

On macOS, with [Homebrew](https://brew.sh):

```sh
brew install --cask starzonmyarmz/tap/ghosted
```

The cask installs the VST3 and CLAP plugins and clears the quarantine
flag, so macOS lets your DAW load them. If you installed Ghosted from
the zip before, delete `Ghosted.vst3` and `Ghosted.clap` from
`~/Library/Audio/Plug-Ins` first: Homebrew won't install over them.

To install all of my plugins at once, trust the tap first, so Homebrew
can load each plugin's cask:

```sh
brew trust --tap starzonmyarmz/tap
brew install --cask starzonmyarmz/tap/audio-plugins
```

On Windows, or without Homebrew, download the zip from
[Releases](https://github.com/starzonmyarmz/ghosted/releases/latest)
and follow `INSTALL.txt` inside it. The plugin isn't signed or
notarized, so macOS may need `xattr -dr com.apple.quarantine` on it
first; `INSTALL.txt` has the exact command.

## Built with

- [nice-plug](https://codeberg.org/RustAudio/nice-plug), pinned to
  [a fork](https://github.com/starzonmyarmz/nice-plug/tree/patina) that
  adds `ActivateContext::gui_context()`.
- [Jost](https://github.com/indestructible-type/Jost) by Owen Earl and
  [Modak](https://github.com/EkType/Modak) by Ek Type,
  under the SIL Open Font License (`ui/fonts`).
- Started from
  [plugin-template](https://github.com/starzonmyarmz/plugin-template).
