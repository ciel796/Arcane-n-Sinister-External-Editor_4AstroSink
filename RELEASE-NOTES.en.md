# MikuMikuWorld4AstroSink 0.796.1

## Changes from 0.796.0 to 0.796.1

### Editing and timeline

- Added the “Show beat subdivision numbers” toggle; integer measure numbers remain visible.
- Insert Blank Measures now opens at a stable size and its division list is drawn above the modal.
- The first-level context menu arranges Ease / Relay Type / Flick Type / Hold Type two per row in compact fixed-width cells; their submenus remain ordinary lists.
- Splitting a normal hold now hides the first segment's tail and the new segment's head; Guide holds stay Guide.
- Hi-Speed, Note Speed, BPM and SE values use clean decimals; SUS writes `81.7`, not `81.69999969`.
- Overlap display now shows “Overlap: N locations” at the top-left and lists the exact stack on hover: normal Tap, critical Tap, Flick, Trace, hold head/tail, relay and Guide, with an `overlapped` suffix.
- Added Format Copy (`Ctrl+Shift+C`): copies notes plus Hi-Speed and SE events in their tick range.
- Hi-Speed/SE paste uses moving ghost boxes with dashed connectors and commits on click; same-tick events are overwritten.
- Speed-only and SE-only paste use the same ghost-and-confirm flow.
- Hi-Speed/SE box selection covers every off-screen event in the tick range.

### Preview

- The information panel supports a custom/hidden title, full-frame color and alpha, six difficulty presets plus custom difficulty and Transparent, and horizontal/vertical resizing.
- Value colors restored: time white, scaled time orange, signature yellow, BPM green, speed red, SE cyan.
- Optional FEVER and skill effects; skill level defaults to 4.
- Backgrounds support images and videos with millisecond offset and brightness. Before/after/failed video shows black; the opening is unaffected.
- Opening credits remain Japanese; the tag band is taller and text-width aware; grid lines are slightly brighter.

### Video export and project

- Official export supports background video, info panel, FEVER/skill effects, fades, measure ranges and ALL PERFECT controls.
- Project renamed to `MikuMikuWorld4AstroSink`, version 0.796.1.
- The release excludes source, PDBs, autosaves and local configuration.
