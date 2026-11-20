# 2026

Patches for **Errant Graces in an Algorithmic World** (2026 playlist), plus the scratch
rigs that came out of the same year.

Filenames here are **working titles**. The released title is usually something else, and
the version numbers are a branch tree rather than a sequence — a fork gets recorded in the
name, the reason for the fork does not. This file is the map between the two.

## Released

| release title | patch file | out |
|---|---|---|
| **Five Four 1 3 1 2** | `FiveFour 1.3.1.2.vcv` | YouTube 2026-10-23 · Patchstorage 2026-10-23 |
| **Still Somewhere Below** | `Still Somewhere Below 2.5.vcv` | YouTube 2026-11-20 |

A `.jpg` and `.txt` sitting beside a `.vcv` mean that version is the released one — the
screenshot and the module credit list.

*Dorian Exploration* (YouTube 2026-10-09) is on the same playlist but has no patch. It's
piano, recorded on the GoPro.

## Working titles still in progress

| working name | becomes | where it is |
|---|---|---|
| `copland_*` | — | unreleased; queue position 4 |
| `Settling in *` | — | unreleased; queue position 5 |
| `dx7_e.piano_1.vcv`, `sounds/dx7_e.piano_1_*` | planned *Two Paths* | sound-design rebuild of the DX7 E.PIANO 1 preset |

## Scratch rigs, not songs

`delay.vcv`, `delay_1.2.vcv`, `Something New.vcv` — the Roland-piano-into-Chronoblob
live-looping bench. Kept because the routing is worth not rebuilding, not because they're
pieces.

## Renames and near-duplicates

- `weird*` → **Still Somewhere Below**. The lineage ran `weird.vcv` → `weird2.vcv` →
  `weird2.1` → `weird2.2` → `weird2.2.2` → `weird2.2.2.2` → `weird 2.4` → `weird2.5`, and
  `weird2.5.vcv` was copied to `Still Somewhere Below 2.5.vcv` at release. Both files are
  kept; the named one is canonical.
- `weird2.2.3.vcv` and `weird2.2.2.3.vcv` are the two branches with the filters **deleted**.
  They're dead ends — see the note below.
- `weird2.2.2,vcv.vcv` and `weird2.2.2.2,vcv.vcv` had a comma where the dot should be.
  Renamed to `weird2.2.2.vcv` and `weird2.2.2.2.vcv`.
- `copland_3.5.3.6vcv.vcv` is **not** a typo of `copland_3.5.3.6.vcv`. It is a different
  patch — same rack plus a Recorder module, saved later.
- Both `copland_3.5.3.6*` files still carry VCV's stock *"Demo patch instructions"* text in
  the Notes module. Replace before that one gets released.

## The two filters in Still Somewhere Below

Worth recording because the file history is confusing. Each Surge FM2 oscillator runs
through a Surge VCF on its way to the mixer. Through `weird2.2` to `weird 2.4` those two
filters were set to **FX Res Warp AP** and **FX Cutoff Warp AP** — allpass, cutoff at zero,
inaudible. That's why bypassing them did nothing and why two branches exist with them
deleted.

In `2.5` they are **LP Cutoff Warp** and **LP Res Warp** — actual lowpass filters with the
cutoff opened up and almost no resonance. FM throws harmonics well past Nyquist; these take
them off. Removing them brings the crackle back. They don't sound like filters because
nothing sweeps and nothing resonates, but they are the only thing between the oscillators
and the mix.
