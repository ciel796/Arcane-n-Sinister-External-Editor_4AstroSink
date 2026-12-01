# MikuMikuWorld4AstroSink 0.796.2

MikuMikuWorld4AstroSink is a chart editor, live preview and video-export tool for Project SEKAI custom charts, based on MikuMikuWorld. This release consolidates every change made between **0.796.0 and 0.796.2**.

- Releases: https://github.com/ciel796/Arcane-n-Sinister-External-Editor_4AstroSink/releases
- Platform: Windows x64, portable, no installer
- License: AGPL-3.0-only

## Download and run

1. Download `MikuMikuWorld4AstroSink-v0.796.2-win64.zip`.
2. Extract it to any folder. Keep `res`, `ffmpeg.exe` and the runtime DLLs.
3. Run `MikuMikuWorld4AstroSink.exe`.

`ffmpeg.exe` is required for official video export and background-video decoding and must not be deleted.

## Changes from 0.796.0 to 0.796.2

### Opening and visuals

- Opening credit labels (lyricist, composer, arranger, Vo., chart) are **always Japanese**, regardless of the UI language.
- The opening title size was adjusted. The tag's black band is slightly taller and now follows the actual text width, so short tags no longer keep an overly long band.
- The difficulty block slides in from behind the jacket; the opening light is dimmer and travels completely off-screen.
- All measure and subdivision grid lines are slightly brighter.

### Timeline and editing

- View menu now has “Show beat subdivision numbers”. Turning it off hides labels such as `1'1`; integer measure numbers remain visible.
- Insert Blank Measures opens at a stable size. Its division list is drawn above the modal instead of behind it.
- In the first-level context menu, the Ease / Relay Type / Flick Type / Hold Type entries are arranged two per row in compact fixed-width cells. Their second-level menus remain ordinary one-item-per-line lists.
- Splitting a normal hold now sets the first segment's tail and the new segment's head to `Hidden`. Guide holds keep their guide type.
- Hold / Guide conversion is available (default `Ctrl+H`).
- Hi-Speed, Note Speed, BPM and SE volume use readable decimals. `81.7` is no longer shown or exported as `81.69999969`; SUS output uses the same clean decimal formatting.
- Overlapping notes show “Overlap: N locations” at the top-left, counting each tick location once. Hovering a warning marker lists the stack at that location: normal Tap, critical Tap, Flick, Trace, hold head/tail, relay and Guide, with an `overlapped` suffix.
- Added **Format Copy** (`Ctrl+Shift+C`, Edit menu and context menu):
  - Copies selected notes together with all Hi-Speed and SE Volume events inside their tick range.
  - Notes, speed changes and SE changes follow the projected drop point together.
  - Hi-Speed ghosts appear on the right of the edit area; SE ghosts appear on the left. Both are translucent dashed boxes with a dashed connector to the target measure line.
  - Everything is committed on click; existing events on the same target tick are overwritten.
  - Speed-only and SE-only paste use the same ghost-and-confirm flow.
  - Normal `Ctrl+C` / `Ctrl+V` behavior is unchanged.
- Hi-Speed/SE box selection now walks every event in the tick range instead of only the controls currently visible on screen. Scrolling no longer prevents selecting off-screen events.
- Overlapping different-colour Holds where both have judgement points, one has a head judgement and the other does not, show a judgement-invalidation warning.
- Holds at high speed (>50) with a Trace head or no head/tail judgement show a possible judgement-loss warning.

### Preview information panel

- The panel follows the in-game HUD style: rounded plate, title tab, inset body and text rows.
- Time, scaled time, time signature, BPM, Hi-Speed and SE volume can be shown or hidden independently.
- Values keep their original colors: time white, scaled time orange, signature yellow, BPM green, speed red, SE cyan.
- The title text is editable and can be hidden.
- The whole frame color is customizable, including the outer plate, title tab, border and inset; alpha transparency is supported.
- Color presets: EASY / NORMAL / HARD / EXPERT / MASTER / APPEND, the chart's custom difficulty color, and Transparent.
- The Transparent preset hides the frame and title, leaving only the inner text.
- The panel can be resized horizontally/vertically with the bottom-right grip; the size is saved.

### FEVER and skill effects

- Optional FEVER and skill effects in the preview.
- FEVER displays edge glow and a `FEVER` label while active.
- Skills display an edge glow and `SKILL Lv.x`.
- Skill level defaults to 4 and can be set from 1 to 4; the same options are available for official video export.

### Background image / video

- Preview backgrounds can be an image or a video.
- Video has a millisecond “Video Offset” control for its appearance time.
- The existing background-brightness slider applies to both images and videos.
- Before the video starts, after it ends, or when decoding fails, the background is black.
- The opening screen does not play the video; it keeps its normal static artwork and is unaffected.
- Video decoding uses the bundled `ffmpeg.exe`; official video export can also include background video.

### Official video export

- Opening animation, fade in/out, full chart or a selected measure range.
- The selected range is applied consistently to chart timing, BGM, Note SE, hit effects and the ALL PERFECT ending.
- Truncated exports hide the ALL PERFECT ending by default, with an explicit option to keep it.
- Exports background image/video, info panel, FEVER/skill effects, HUD and judgement effects.
- Uses `ffmpeg.exe` and a raw-frame pipe to produce H.264/AAC MP4.

### Project and release

- Project name, window title, EXE metadata and CMake project are now `MikuMikuWorld4AstroSink`.
- Version 0.796.2.
- The release contains only runtime files: EXE, runtime DLLs, `ffmpeg.exe`, `res`, licenses and documentation. It does **not** contain source code, PDBs, autosaves or local configuration.
- Old `MikuMikuWorld4SS` executables and naming were removed.

## Keyboard shortcuts

| Action | Shortcut |
| --- | --- |
| Play / pause | `Space` |
| Copy | `Ctrl+C` |
| Format Copy (notes + speed + SE) | `Ctrl+Shift+C` |
| Paste | `Ctrl+V` |
| Flip paste | `Ctrl+Shift+V` |
| Undo / redo | `Ctrl+Z` / `Ctrl+Y` |
| Hold / Guide conversion | `Ctrl+H` |
| Select all | `Ctrl+A` |
| Settings | `Ctrl+,` |

## Release package

- File: `MikuMikuWorld4AstroSink-v0.796.2-win64.zip`
- Contains: `MikuMikuWorld4AstroSink.exe`, runtime DLLs, `ffmpeg.exe`, `res`, `Licenses`, README and release notes.
- Does not contain: source code, PDBs, `autosave`, `library` or a local `app_config.json`.

## License and credits

Released under **AGPL-3.0-only**. Based on and modifies:

- [crash5band/MikuMikuWorld](https://github.com/crash5band/MikuMikuWorld) (MIT)
- [TootieJin/pjsekai-overlay-APPEND](https://github.com/TootieJin/pjsekai-overlay-APPEND) (AGPL)

See `LICENSE` and the `Licenses` directory in the release package for full texts.
