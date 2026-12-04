# Maolan Shortcuts and Gestures

## Platform Conventions

`Mod` means Ctrl on Linux, FreeBSD, and Windows, and Cmd on macOS. On macOS:

- Secondary click means a two-finger trackpad click/tap, Control-click, or the right side of a Magic Mouse. Control+left-drag is also accepted for secondary-drag editing.
- Option+click or Option+drag replaces middle-click or middle-drag. On clips and notes, Option+click performs the middle-click action while Option+drag copies. In EQ, Option-click toggles Listen and Option-drag adjusts the dynamic target.
- Option+drag copies clips and notes instead of Ctrl+drag on other platforms.
- Two-finger scrolling replaces the mouse wheel. Cmd+Left and Cmd+Right are aliases for Home and End.

## Keyboard Shortcuts

### Global / Session

- `Mod+N`: New session
- `Mod+O`: Open session
- `Mod+S`: Save session
- `Mod+Shift+S`: Save session as
- `Mod+I`: Import files
- `Mod+E`: Open export dialog
- `Mod+T`: Add track
- `Mod+A`: Select all (in pitch-correction view: selects all segments)
- `Mod+R`: Toggle session record arm
- `Mod+L`: Send transport panic / MIDI panic
- `Mod+Z`: Undo
- `Mod+Shift+Z`: Redo
- `Mod+Y`: Redo
- `Delete` or `Backspace`: Remove selected item(s)
- `Escape`: Cancel or clear the current context-dependent interaction
- `S`: Toggle the Shortcuts pane
- `M`: Toggle the Modulators pane
- `C`: Toggle the Clips pane
- `G`: Toggle the Groove pane (select one clip to edit its groove)
- `X`: Toggle the cut indicator (a vertical guide line showing where a cut would land; only visible in workspace view)
- `N`: Create a marker at the playhead
- `B`: Toggle bypass for the selected plugin
- `Shift+C`: Close the track's inner connections view or MIDI editor
- `1`: Switch to Workspace view
- `2`: Switch to Connections view
- `3`: Open the Mixer view, which is the [MixOSC interface](./mixosc.md)
- `4`: Switch to Session view

### Transport

- `Space`: Toggle play/stop
- `T`: Toggle metronome
- `Shift+Space`: Pause (arrangement); stop all session clips when Session view is focused
- `Home` or `Cmd+Left` on macOS: Rewind to start
- `End` or `Cmd+Right` on macOS: Rewind to end

### Session View

- `↑` / `↓` / `←` / `→`: Navigate selected clip slot
- `Return`: Launch or stop the selected slot
- `Shift+Space`: Stop all session clips
- `Rec to Arr` button: Start recording playing session clips into the arrangement
- `Left click slot`: Cycle play/stop participation in scene launches
- `Right click slot`: Clear play/stop participation
- `Middle click slot`: Clear the clip reference
- `Right click scene`: Open the rename/remove menu
- `Double click track strip`: Open the track's connections

### Piano Tools

- `Q`: Quantize selected notes
- `H`: Humanize selected notes
- `G`: Groove selected notes

### Audio Editor

- `Escape`: Close the audio editor (same as the toolbar × button); when an editor dialog is open, the dialog is cancelled instead
- `Mod+Left drag selection edge`: Draw the symmetric xfade region inside the selection (used as the loop crossfade by the Sampler)
- `Left click`: Move the playhead; `Left drag`: Select a range
- `Scroll`: Zoom the waveform in or out around the pointer
- `Horizontal scrollbar`: Move through the waveform when zoomed in
- `Double click`: Select the marker region
- `Right click`: Create a marker
- `Middle click` near a marker: Delete it; away from a marker: Resize the selection

## Mouse Actions and Gestures

### Workspace / Track List

- `Left click track`: Select track
- `Mod+Left click track`: Add track to the current selection
- `Double click track`: Open the track plugin/routing graph
- `Right click track`: Open track context menu
  - Track actions such as automation lanes, rename, sends/returns, MIDI learn, freeze/flatten, and template save depending on track state
- `Drag track` (grab track body): Reorder track
- `Drag bottom track edge`: Resize track height

### Timeline Clips

- `Left click clip`: Select clip
- `Left click empty editor`: Deselect clips
- `Left drag clip`: Drag/move clip (or group if multi-selected)
- `Ctrl+drag clip` (`Option+drag` on macOS): Copy clip while dragging
- `Drag clip left/right edge`: Resize clip bounds
- `Shift + drag clip left/right edge`: Stretch audio clip with the built-in timestretch renderer on drop
- Snapping is applied during drag-and-drop based on the current snap mode; the "Clips" snap mode enables snapping to other clip start/end positions
- `Drag clip fade handles`: Resize fade-in/fade-out
- `Middle click clip`: Split clip at current cursor/snap position
- `Double click MIDI clip`: Open MIDI piano roll
- `Double click audio clip`: Open the embedded audio editor
- `Right click clip`: Open clip context menu
  - Clip actions such as group/ungroup, rename, take-lane controls, mute/unmute, pitch correction, fade toggle, and audio stretch actions for audio clips

### Track Header Markers

- `Right click empty marker/header area`: Open the create-marker dialog at the snapped timeline position
- `Left drag marker`: Move marker horizontally; snapping is applied on drop (supports "Clips" snap mode)
- `Right click marker`: Rename marker

### Selection Gestures

- `Left drag on empty editor`: Marquee clip selection rectangle
- `Right drag on MIDI lane`: Create empty MIDI clip

### Automation Lanes

- `Right drag empty area`: Draw a straight automation ramp between the press and release points (same interaction as the MIDI controller lane). A click without movement inserts a single point.
- `Right click point`: Delete automation point

### Ruler (Top Timeline)

- `Left click`: Move transport playhead
- `Left drag`: Set loop range (snap-aware, supports "Clips" snap mode)
- `Middle drag inside loop range`: Move the entire loop range
- `Middle drag loop edge`: Adjust loop start or end point
- `Mouse wheel`: Zoom the timeline

### Zoom Controls

- Main editor zoom: Bottom-right horizontal slider
- Piano roll horizontal zoom: Bottom slider in the MIDI editor
- Piano roll vertical zoom: Right-side vertical slider in the MIDI editor

### Tempo / Time Signature Lane

- `Left click marker`: Select marker
- `Shift+Left click marker`: Add/remove marker from selection
- `Left drag selected marker(s)`: Move marker(s) in time (supports "Clips" snap mode)
- `Left click empty timing lane`: Clear timing selection and move the playhead
- `Left drag empty timing lane`: Clear timing selection and set session or punch range (supports "Clips" snap mode)
- `Right click marker`: Open marker context menu
  - Duplicate
  - Reset to previous
  - Delete
- `Right click empty timing lane`: Clear timing selection
- `Middle click` on tempo lane: Add tempo point (supports "Clips" snap mode)
- `Middle click` on time-signature lane: Add time-signature point (supports "Clips" snap mode)
- `Middle drag` inside a session or punch range: Move the range
- `Middle drag` an existing session or punch-range edge: Adjust its start or end (supports "Clips" snap mode)
- `Mouse wheel` over left control zone on tempo row: Adjust tempo
- `Mouse wheel` over left control zone on time-signature row, left half: Adjust numerator
- `Mouse wheel` over left control zone on time-signature row, right half: Adjust denominator

### Piano Roll (Mouse)

- `Click/drag notes`: Select and move notes
- `Drag note edge`: Resize note start/end
- `Left drag empty area`: Box-select notes
- `Right drag empty area`: Create notes
- `Middle click note`: Delete note
- `Mouse wheel over note`: Adjust note velocity
- `Controller lanes`: Left drag adjusts a point/value, middle click/drag erases, right drag draws
- `Mouse wheel over controller event`: Adjust controller value
- `SysEx lane`: Left drag moves SysEx event, double click opens SysEx editor

### Pitch Correction

- `Right click audio clip -> Pitch Correction`: Open the pitch-correction editor when transport is stopped
- `Left click pitch segment`: Select one segment
- `Shift+Left click pitch segment`: Add/remove a segment from the selection
- `Left drag selected pitch segment(s)`: Retarget one or many selected segments vertically
- `Left drag empty area`: Box-select pitch segments
- `Shift+Left drag empty area`: Add box-selected segments to the current selection
- `Double click pitch segment`: Snap the clicked segment, or the current selected group, to the nearest semitone
- `Mod+A` in pitch-correction view: Select all segments
- `Mod+Z` / `Mod+Shift+Z` / `Mod+Y` in pitch-correction view: Undo/redo local pitch-segment edits

### Plugin Graph

- `Drag plugin node`: Move plugin node in graph
- `Drag from port to port`: Create audio or MIDI connection
- `Select connection + delete`: Remove selected graph connection
- `Select plugin + delete`: Remove selected plugin instance

### Track Inner Connections

- `Shift+C`: Close the track's inner connections view (same as clicking ×)
- `Double click track in Connections view`: Return to Workspace and open that track's inner connections
- `Shift+left-drag` on empty connections canvas: Pan the inner graph (track and plugin connections)

### Plugin Editors

- `Maolan EQ`: Middle-drag the selected bell band dot to create or adjust its dynamic range target
- `Maolan Compressor`: Left-drag the white gain contour to adjust Gain/Makeup; middle-drag it to adjust Range; right-drag it to adjust Threshold. The yellow contour adjusts Range directly, and the blue contour adjusts Threshold directly.

## Shortcuts Pane

The in-app Shortcuts pane can be shown or hidden with `S` or via **View → Shortcuts**. It displays context-sensitive shortcuts for the active view (workspace, piano roll, pitch correction, or plugin graph) and highlights the relevant entry when hovering a widget that has a shortcut hint.

## Clips Pane

The in-app Clips pane can be shown or hidden with `C` or via **View → Clips**. It lists every audio and MIDI clip in the session, grouped by track. Clips belonging to the currently selected track(s) are highlighted in the pane; this highlighting is only in the Clips pane and does not change the main editor or timeline.

Deleting a clip from a track does not discard it: the clip moves to the "Unused" section at the bottom of the Clips pane and stays part of the session. A clip counts as unused only when it is used in neither the edit view (no track holds it) nor the live view (no session slot references it) — a clip removed from the timeline but still assigned to a session slot keeps playing in the live view and does not appear in the Unused section until the slot is cleared. Clips in the pane can be dragged onto a track in the editor (placed at the drop position, using the current snap mode): dragging a track's clip copies it with a fresh id, while dragging an unused clip moves it out of the Unused section. Pane clips can also be dragged directly onto a session slot in the live view to assign them to that slot. Re-adding an unused clip to a track via undo also removes it from the Unused section. **File → Delete unused files** permanently removes an unused clip — from the pane and from the session — and deletes its media, but only when no session slot of the current branch references the clip and no other branch/session file still references its media.

## Notes

- Current keyboard handling is `Mod`-based in code paths.
- Some actions are context-dependent (current view/tool/selection state).
- The `Q` / `H` / `G` piano shortcuts act on the current piano-roll note selection.
- In pitch-correction view, undo/redo applies to the local correction editor instead of global engine history until you leave the view or press `Apply`.
- Audio clip stretching is rendered in-process with the timestretch library.
- The main editor zoom is geometric rather than linear, so equal slider movement produces equal zoom-ratio changes.
- `Group` is only enabled when the current selection contains two or more non-group clips from the same track and clip type.
- `Split` is blocked for grouped clips; ungroup first.
- Per-clip plugin graphs are audio-only and are currently built for Unix code paths.
