# Metal Drop C rig: instrument maps

Maps for Odin II, EZbass Modern, EZdrummer Metal Machine, EZkeys Grand Piano and
Kontakt Free Orchestra (Sul Tasto strings, Bold Legato Brass). Ranges and tuning
were measured on one machine on 2026-12-25; anything not confirmed is marked
UNVERIFIED in the map or named as unmeasured in its notes.

## Restore

These are copies. Reaper Daemon reads the ignored, per-machine locations:

| Copy from | To |
|---|---|
| `maps/guitar-bass/*.json` | `instruments/maps/user/` |
| `maps/drums/*.json` | `skills/drum-apparatus/maps/` |
| entries in `library.json` | merge into `instruments/user.json` (don't overwrite an existing file) |

Plugin chains and the mixed drum rig are not included: this repository is public
and those files hold raw plugin state. Load each sound by hand, then run
`python reaperd.py instrument save <name> --track <track> --role <role>`.
