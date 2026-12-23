# M-VAVE FM-1 Firmware

Kid-friendly fan firmware for the M-VAVE FM-1. Pick a picture, it loops; add another on top. Piano playing and recording built in.

## Download

Each firmware is stored base64-encoded. Decode it to get the `.fwsc` file:

- **Sprunked** (Sprunki + Mustard): [`sprunked/sprunked.fwsc.b64`](sprunked/sprunked.fwsc.b64)
- **Godzilla**: [`godzilla/godzilla.fwsc.b64`](godzilla/godzilla.fwsc.b64)

Decode on Mac/Linux:
```sh
base64 -d sprunked.fwsc.b64 > sprunked.fwsc
base64 -d godzilla.fwsc.b64 > godzilla.fwsc
```
On Windows PowerShell:
```powershell
[IO.File]::WriteAllBytes("sprunked.fwsc", [Convert]::FromBase64String((Get-Content sprunked.fwsc.b64 -Raw)))
```

## Test without hardware
Open https://joakimeriksson.github.io/fm1-emu/ , drop in the decoded `.fwsc`, tap Start.

## Flashing real hardware
Back up your full flash first and keep the official V15 restore image ready. Never interrupt a flash.

---

## Sprunked controls
Sprunki Phase 1 / Phase 2 and Colorbox Mustard loop layering, piano, and recording.

- **Home:** SELECT turn, PLAY pick Sprunki / Mustard (Mustard = yellow background, magenta focus box)
- **LOOP mode (default):** SELECT move, PLAY add/remove a looping layer, piano keys toggle characters, HOME back. Find a sound, it loops, add another on top (max 7)
- **ARP:** LOOP <-> PIANO
- **PIANO mode:** SELECT choose character, keys play that sound pitched like a piano, OCT-/OCT+ octaves, REC record a 1-bar track (up to 4, loops in sync), long-press REC clears last track, PLAY mutes/unmutes tracks
- **Black key or SEQ:** Phase 1 (100 BPM) <-> Phase 2 (140 BPM)
- **Knobs (live while turning):** K1 piano bend -12..+12, K2 piano length 1..10, K3 loop bend -12..+12 (bar-locked), K4 loop speed 0.50x..2.00x — layers and recorded tracks stay in sync
- **MASTER:** volume, kid-capped

## Godzilla controls
50 kaiju/dubstep voices over one harmonizing progression (Dm | Dm | Bb | A, 92 BPM) — any stack of beats/bass/melody/voice harmonizes.

- **Boot:** Showa roar + title screen; any key skips. HOME = title, PLAY = creature picker
- **LOOP (default):** pick a monster picture, PLAY loops it, pick another and it joins next bar (max 7). SELECT move, keys toggle creatures, HOME back
- **ALGO knob:** opens a top menu — dial through all 84 sounds (every monster's LOOP and ROAR, CHARGE, BEAM, 14 dubstep voices) while loops keep playing. Keys preview the highlighted sound; PLAY or SEL confirms and makes it your piano voice over the loops. HOME or 8 seconds closes the menu
- **Roars are separate:** pick a monster's ROAR and play it pitched across the piano keys, shaped live with K1 bend and K2 length
- **ARP:** LOOP <-> PIANO. In PIANO, SELECT picks the creature/voice, OCT-/OCT+ octaves, REC records a 1-bar track (up to 4), long-press REC clears, PLAY mutes/unmutes tracks
- **Knobs (live while turning):** K1 piano bend, K2 piano length, K3 loop bend (bar-locked), K4 loop speed 0.50x..2.00x
- **MASTER:** volume, kid-capped

---

Fan projects for personal use. Sprunki, Colorbox Mustard, and Godzilla characters/sounds belong to their respective creators; not affiliated or endorsed.
