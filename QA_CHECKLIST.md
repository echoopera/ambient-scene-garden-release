# Release QA Checklist

Product page: https://echoopera.com/ASG/

## Package Verification

- [ ] `Ambient-Scene-Garden-0.1.0.ablx` is present.
- [ ] Package installs or loads in the target Ableton Live build.
- [ ] ASG appears in the MIDI clip context menu.
- [ ] ASG modal opens without errors.

## UI Verification

- [ ] Title reads `Ambient Scene Garden`.
- [ ] Product tagline is visible.
- [ ] Create Garden button is visible in the upper-right.
- [ ] Cancel button is visible in the upper-right.
- [ ] Footer message is visible without scrolling.
- [ ] `REGEN` button has an orange stroke and reads as clickable.
- [ ] Observation text is capped at three lines.
- [ ] Full observation popover is readable.
- [ ] Scene `WHY?` popovers are readable.
- [ ] Grid cell popovers are readable.

## MIDI Seed Tests

- [ ] Printed chord clip generates useful MIDI.
- [ ] Melodic Seed clip generates useful MIDI.
- [ ] Sparse single-note trigger Seed keeps ASG cautious and scale-aware.
- [ ] Dense/cluster Seed does not create unusable clutter.

## Expressive Chords / Chord Print

- [ ] ASG detects an Expressive Chords-style MIDI effect when present.
- [ ] Chord Print banner appears only when relevant.
- [ ] `Prepare Chord Print` creates or focuses the cache workflow.
- [ ] Printed chord clip can be used as the new Seed.
- [ ] Generated result improves when ASG reads the printed chord notes.

## Track Placement

- [ ] Generated clips land on expected instrument tracks when `Use / clone instrument tracks` is selected.
- [ ] ASG does not create surprising blank duplicate tracks in that mode.
- [ ] `Create blank ASG tracks` works when selected.
- [ ] Generated scenes and clips are clearly named.

## Musical Usefulness

- [ ] Seed relationship is audible.
- [ ] Foundation feels useful as a low/stable layer.
- [ ] Harmony supports the Seed.
- [ ] Motif preserves recognizable identity.
- [ ] Shimmer adds highlights without taking over.
- [ ] Mist/Bloom/Drift/Shadow/Dissolve/Return feel meaningfully different.

## Privacy/Security

- [ ] Tester package contains only `manifest.json` and `dist/extension.js`.
- [ ] No runtime logs reveal clip, track, or device names.
- [ ] No network calls are made.
- [ ] No unexpected files are written to disk.

## Release Decision

- [ ] Pass: ready for controlled testers.
- [ ] Hold: needs fixes before sharing.

Notes:

