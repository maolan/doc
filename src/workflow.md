# Maolan Workflow

A typical Maolan session starts with tracks and routing, then adds recorded or
imported clips and refines their placement on the timeline. The Workspace is
the main view for this work.

## Switching views

Use the number keys to switch between the main session views:

- **1 — Workspace:** Arrange and edit clips on the timeline, record tracks, and
  work with track and mixer controls. Audio and MIDI editors also open here.
- **2 — Connections:** Route audio and MIDI between tracks, folders, and
  hardware ports. Double-click a track to inspect its internal routing.
- **3 — Mixer (MixOSC):** Open the MixOSC interface for working with a
  connected hardware mixer. See the [MixOSC documentation](./mixosc.md).
- **4 — Live Session:** Launch clips from scene and track slots during a
  performance. Scenes coordinate the launch of multiple clips.

These views show the same session. Changing a clip, connection, or mix control
in one view changes it in the others as well.

## Saving and managing sessions

Use **File → New** or **Mod+N** to start an empty session, and **File → Open**
or **Mod+O** to open an existing session folder. Save with **Mod+S**. Use
**File → Save as** or **Mod+Shift+S** to choose a new session directory. Save
before importing files, creating branches, or recording a Live performance to
the arrangement, since those operations require a session folder.

Maolan writes autosave snapshots every 15 seconds. When you open a session with
a newer recoverable snapshot, Maolan shows an autosave recovery dialog. Review
the recovery summary and confirm recovery to apply it, or choose **Ignore** to
open the normally saved session instead.

**File → Consolidate** collects supported plugin resources into the session and
copies global groove templates into its `grooves/` directory. Use it before
moving a session to another computer, and keep the session's resource
directories together.

Deleting a timeline clip does not immediately delete its media. **File → Delete
unused files** permanently removes unused clips and media that are not
referenced by the arrangement, Live slots, or another branch. Save first and
review what you no longer need before using this cleanup operation.

## Creating and connecting tracks

1. Press **Mod+T** to open the Add Track dialog. **Mod** is Ctrl on Linux,
   FreeBSD, and Windows, and Cmd on macOS.
2. Enter a name and choose whether to create a normal track or a folder. For a
   normal track, set the number of audio and MIDI inputs and outputs. You can
   create several tracks at once or start from a track or folder template.
3. Create the track, then select it in the Workspace to adjust its recording
   and mixer controls. Drag tracks in the track list to reorder them or place
   them inside folders.

Press **2** to open Connections View. Drag from a compatible output port to an
input port to create a route. For example:

- Connect a hardware input to a track input before recording.
- Connect one track's output to another track's input to share or process its
  signal.
- Connect the Master output to the hardware outputs connected to your speakers
  or headphones.

Audio and MIDI ports can only be connected to compatible ports of the same
kind. Double-click a track to open its focused graph, where you can connect its
input, plugins, and output. Select connection lines when you want to remove or
otherwise manage existing routes.

## Organizing tracks with folders

Folder tracks group related tracks so you can organize, route, process, and mix
them together. A folder track can contain ordinary tracks, other folder tracks,
and its own plugins, allowing nested groups with shared processing. For example,
you might place several drum tracks in a **Drums** folder.

1. Press **Mod+T**, choose **Folder**, enter a name, and create the folder.
2. Drag an existing track onto the folder in the track list. A yellow outline
   around the folder indicates that the track will be placed inside it. You can
   also drag tracks out of a folder or reorder its child tracks.

Folders do not hold clips themselves; their child tracks contain the audio or
MIDI material. Double-click the folder to open its internal routing graph.
Connect the child track outputs to the folder output so their signals pass
through the group. The folder's own input and output ports form the boundary
between its child tracks and the rest of the session.

You can add plugins to a folder to process the combined signal from its child
tracks. Its mixer fader then controls the group's output level. Connect the
folder output to another track or to the Master output in Connections View as
needed.

## Using track, folder, and session templates

Templates save reusable configurations so you do not have to rebuild common
track setups or session layouts.

### Track and folder templates

To save a track or folder as a template, right-click it in the track list and
choose **Save as template**. Enter a name and click **Save**. Saving a folder
also saves its child tracks and internal routing.

To create a new track from a template, press **Mod+T**, choose **Track** or
**Folder**, and select the template in the Add Track dialog. Set the name and
number of tracks to create as usual.

To apply a template to an existing track or folder, right-click it and choose
**Apply template**. Select a template and click **Apply**. The target and
template must have the same audio and MIDI input and output counts; the dialog
reports whether they are compatible. Track and folder templates are separate,
so choose one that matches the target type. Applying a template restores its
saved internal connections, including child-track routing for a folder.

### Session templates

To save the current session as a reusable starting point, choose **File → Save
as template**, enter a name, and save it. To start from that template, choose
**File → New** and select its name instead of **Empty**.

After starting from a session template, use **File → Save as** to save your work
as a separate session before making changes you do not want in the template.
Session templates are useful for recurring setups such as track layouts,
routing, plugins, tempo maps, and other starting material.

## Working with branches

Branches keep alternative versions of a session in the same session directory.
Use them to try a different arrangement, mix, or set of edits without losing
the version stored on another branch. Save the session before using branches,
and save your latest changes before creating or switching branches.

Choose **File → Branches** to open the branch manager. It lists the available
branches and marks the current one.

### Creating and switching branches

To create a branch, enter a new branch name and click **Create**. Maolan copies
the current branch, gives the copy the new name, and switches to it. Subsequent
edits and saves affect the new current branch.

To load another branch, click **Switch** beside its name. The branch manager
closes and Maolan reloads the session using that branch's saved state.

### Copying tracks from another branch

To reuse only part of another branch, click **Tracks** beside its name. Maolan
lists the tracks saved in that branch. Click **Copy** beside a track to copy it
into the current branch without replacing the rest of the current session.

### Merging and resetting branches

Click **Merge** beside another branch to replace the current branch's state
with that branch's state. Despite its name, this is a whole-session copy, not a
track-by-track combination of the two branches. Maolan records a merge snapshot
for the current branch in the session's `.maolan_commits/` directory and then
reloads it.

Click **Reset** beside another branch to overwrite the current branch with that
branch's saved state and reload it. This discards the current branch's previous
saved state; use it only when you intend to make the two branches identical.
To preserve both versions, create a new branch before merging or resetting.

## Adding and changing tempo and time signature

The timing area above the tracks contains separate lanes for tempo and time
signature. Each point changes the timing from its position onward, allowing the
session to change tempo or meter partway through.

To add a tempo point, middle-click an empty position in the tempo lane
(**Option+click** on macOS). To add a time-signature point, middle-click an
empty position in its lane. The current snap mode controls where the new point
is placed.

Select a point to edit its value in the timing controls:

- For tempo, enter the new speed in beats per minute (BPM).
- For time signature, enter the numerator and denominator, such as `6` and `8`
  for 6/8 time.

Drag selected points horizontally to move them. **Shift+click** adds a point to
the selection or removes it from the selection. Right-click a point for actions
such as **Duplicate**, **Reset**, and **Delete**; **Reset** restores the value
from the preceding point. Use **Clear** in the timing controls to clear the
selection.

Tempo and signature changes update the bar and beat ruler and affect
tempo-synchronized playback and modulation. Existing audio is not automatically
stretched to follow a new tempo; use audio stretching separately when needed.

## Using markers and transport navigation

Markers identify sections and useful positions in the session. Press **N** to
create a marker at the playhead, or right-click an empty position in the marker
ruler to create one at the snapped timeline position. Right-click an existing
marker to rename it, drag it to move it, or middle-click near it to delete it.

Use **Space** to play or stop, **Shift+Space** to pause, and **Home** or **End**
to jump to the beginning or end. On macOS, **Cmd+Left** and **Cmd+Right** are
aliases for Home and End. Scroll over the timeline to zoom, and use the bottom
right zoom slider for precise adjustment. The loop, session, and punch lanes
provide additional navigation and recording regions.

## Creating and importing clips

Record onto an armed, connected track to create audio or MIDI clips.

To compose a new MIDI clip without recording:

1. Create a track with MIDI input and output ports.
2. In the track's timeline lane, right-drag from the desired start position to
   the desired end position. Releasing the mouse button creates an empty MIDI
   clip; the current snap setting controls its boundaries.
3. Double-click the clip to open it in the piano roll.
4. Right-drag in an empty part of the piano roll to draw a note. The horizontal
   position sets its start time and length, while the vertical position sets
   its pitch.

Drag notes to move them, drag a note's edge to change its length, and use the
mouse wheel over a note to adjust its velocity. Middle-click a note to delete
it. You can also select notes and press **Q** to quantize their timing.

To import existing material:

1. Open or save the session first; importing requires a session folder.
2. Press **Mod+I** and select one or more WAV, OGG, MP3, FLAC, MID, or MIDI
   files.
3. Maolan imports each file into the session, creates a matching audio or MIDI
   track, and places its clip at the start of the arrangement.

Imported audio is converted to WAV in the session. You can then move clips by
dragging them, copy them with **Ctrl+drag** (**Option+drag** on macOS), and use
the timeline snap setting to align their positions.

Press **C** to open the Clips pane. It lists clips by track and includes an
**Unused** group for material that is not placed on a track. Drag a clip from
this pane onto a compatible track to reuse it; dragging a clip that is already
on a track creates a new copy.

## Recording audio and MIDI

To record audio or MIDI onto a track:

1. Create a track with the appropriate audio or MIDI input, then connect the
   desired hardware input in Connections View. For a software instrument, load
   the instrument and connect the track's MIDI input through it to audio output.
2. Arm the track for recording. Enable input monitoring if you want to hear the
   incoming signal before and during recording.
3. Check the input level and track routing. Set a comfortable level that leaves
   headroom and avoids clipping.
4. Position the playhead and enable session recording with **Mod+R**. Press
   **Space** to start the transport if it is not already running.
5. Perform the part, then stop the transport. Maolan creates an audio or MIDI
   clip containing the recorded material on the armed track.

For punch recording, create a punch range in the timing area and enable the
punch toolbar button before recording. Recording is limited to that range while
punch mode is active. Use the loop range separately when you want repeated
playback or recording passes.

Disarm tracks you are not recording to prevent accidental new clips. Recorded
clips can be edited like imported clips; MIDI recordings can also be opened in
the piano roll for note editing and quantization.

## Generating audio and MIDI with AI

Maolan can generate new arrangement material from text prompts. Open or save a
session first, then choose **Track → Generate audio** or **Track → Generate
MIDI**. Generated material is imported into the session as a new track and
clip.

For audio generation, choose a model family:

- **HeartMuLa** provides the `happy-new-year` and `RL` model options for music
  generation from a text or lyrics prompt, with optional style tags.
- **ACE-Step 1.5** provides `acestep-turbo` and `acestep-sft` for prompt-driven
  instrumental generation. The turbo option also provides a choice of
  language-model planner size.

Set the desired tempo, key, time signature, and duration, then adjust generation
settings such as guidance scale and step count. Start generation and wait for
Maolan to import the resulting audio track.

Audio generation runs on the CPU or Vulkan backend, depending on the selected
model and settings. Model weights are not bundled with Maolan and may need to be
downloaded on first use. Model availability and hardware requirements vary by
model and backend.

For MIDI generation, choose one of two approaches:

- **Text to MIDI** interprets prompt details such as tempo, key, time signature,
  instrument, and style, then creates a sequence deterministically without
  loading a neural model. It provides sequence-length and seed settings.
- **MIDI-LLM** uses a Llama 3.2 1B checkpoint fine-tuned with a music-token
  vocabulary. It provides token-limit and sampling controls.

Both MIDI approaches support tempo, key, and time-signature settings. After
generation, open the new MIDI clip in the piano roll to edit or quantize the
result, route it through an instrument, and treat it like any other session
clip.

## Working in Live Session

Press **4** to open Live Session. The session matrix contains one horizontal
strip per track and one clip slot per scene. The Master strip provides scene
controls and the hardware output controls.

### Placing clips in slots

Press **C** to open the Clips pane, then drag an audio or MIDI clip onto an
empty slot on a compatible track. You can drag clips that are already used in
the arrangement as well as clips from the **Unused** group. The slot references
the session clip rather than creating unrelated audio or MIDI data, so edits to
the clip are available in both Live Session and the Workspace.

Each Live slot has its own groove setting, initially empty. Select a slot and
press **G** to change its groove without changing the source clip or other
slots. Moving or duplicating a slot preserves this setting.

To remove a clip from a slot, middle-click the slot (**Option+click** on
macOS). This clears the slot's clip reference; it does not delete the clip from
the session.

### Creating and launching scenes

A scene groups slots across the tracks so their clips can be launched together.
For example, one scene might contain the drums, bass, and chords for a verse,
while the next contains the clips for a chorus.

1. Click **+** in the Master strip to add a scene.
2. Place clips in that scene's slots on the desired tracks.
3. Use the scene control in the Master strip to select or queue the scene.

Right-click a scene in the Master strip to rename or remove it. Each scene has
its own launch quantization and can have a tempo. Scene quantization coordinates
the launch of its clips.

For each clip in a scene, choose one of three actions when that scene launches:

- **Play:** Start the clip.
- **Stop:** Stop the clip if it is playing.
- **No change:** Leave the clip's previous playing or stopped state unchanged.

Left-click a slot to cycle through these actions. Right-click the slot to select
**No change**. The currently playing scene and queued or selected slots are
highlighted.

Use the arrow keys to select a slot and **Return** to launch or stop it directly.
Press **Space** to start or stop live playback, and **Shift+Space** to stop all
Live Session clips.

You can also configure slot launch quantization independently of the scene and
set the clip's loop range. Slot quantization controls that clip's launch timing;
scene quantization controls coordinated scene launches.

### Recording a Live performance into the Workspace

Save the session before recording to the arrangement. Prepare and audition your
scenes, then click **Rec to Arr**. Maolan prepares tracks that contain Live
Session clips for recording and starts the transport if it is stopped.

Launch clips and scenes as the performance progresses. Maolan records the
resulting clip launches into the tracks' Workspace arrangements, including each
slot's groove settings. Stop the transport when the performance is finished,
then press **1** to review and edit the recorded arrangement.

## Using groove templates

Groove templates apply reusable timing and dynamics patterns to audio and MIDI
clips. Maolan uses gzip-compressed Ableton **`.agr`** files; it does not provide
a built-in swing preset.

To import and apply a groove template:

1. Select one arrangement clip, or select a slot in Live Session, and press
   **G** to open the Groove pane. You can also choose **Groove** from an
   arrangement clip's context menu.
2. Click **Import Ableton .agr…** and select the template. Maolan copies it into
   the global groove library at `~/.config/maolan/grooves/`, making it available
   in other sessions.
3. Select the template from the Groove pane's drop-down list. This list includes
   both the global library and the current session's `grooves/` directory.

For MIDI, the template's note times provide timing offsets and its note
velocities provide the dynamics pattern. Use **Base** to select the timing grid,
**Quantize** to move notes toward the straight grid before applying the groove,
**Timing** to scale its timing offsets, **Random** to add per-voice timing
variation, and **Velocity** to scale its velocity pattern. Negative Velocity
values invert the dynamics pattern.

Audio groove moves each grid point to the nearest sample matching its template
timing while preserving pitch between grid points. Quantize and Velocity apply
only to MIDI. Grooves work with mono and stereo audio as well as MIDI.

The template's timing and velocity data are stored with the clip, so the
original `.agr` file is not needed for later playback or export. Live slots have
independent groove settings: changing a slot's groove does not change its source
clip or other slots.

Use **File → Consolidate** to copy global groove templates into the session's
`grooves/` directory. Keep that directory with the session when moving it to
another computer so its template library remains available.

## Resizing and stretching audio clips

Drag an audio clip's left or right edge to resize it. Ordinary resizing changes
the clip's visible bounds without changing the playback speed of its source
audio. Dragging the left edge changes where playback begins within the original
recording, without deleting the hidden audio.

To change the clip's duration while preserving its pitch, hold **Shift** while
dragging its left or right edge. Release the mouse button to render the new
length with Maolan's built-in timestretch processor. The current snap mode is
applied during the edit.

Both operations are non-destructive: they do not rewrite the original source
recording. Use ordinary resizing to trim or reveal material, and Shift-drag
stretching to fit audio to a different amount of timeline space. After editing,
adjust the clip's fade handles if the new boundaries need smoother transitions.

## Editing clips

Drag clips to move them, or use **Ctrl+drag** (**Option+drag** on macOS) to copy
them. The snap setting controls alignment to bars, beats, subdivisions, other
clip edges, or no grid. Middle-click a clip to split it at the current cursor or
snap position. Grouped clips must be ungrouped before they can be split.

Right-click a clip to rename it, mute or unmute it, reverse it, or group and
ungroup related material. Grouping is available for two or more non-group clips
of the same type on the same track. Grouped clips stay together when arranged
or reused.

New audio clips have short 64-sample fade-ins and fade-outs. Drag the fade
handles to adjust them, or use the context menu to enable or disable fades.
Moving and copying clips preserves their fade settings.

Press **Delete** or **Backspace** to remove selected clips from the arrangement.
A removed clip remains in the Clips pane's **Unused** group unless a Live slot
still references it. Use **Mod+Z** to undo an edit and **Mod+Shift+Z** or
**Mod+Y** to redo it.

## Using focused audio and MIDI editors

Double-click an audio clip to open the embedded audio editor. Select a waveform
range to apply fades or gain, reverse audio, delete material, or replace the
selection with silence. Use the editor's undo and redo controls to review
changes. Embedded edits remain associated with the session clip and are saved
with the session. See the [Maolan Editor documentation](./editor.md) for
waveform navigation, markers, and export options.

Double-click a MIDI clip to open the piano roll. Alongside note editing, use
controller lanes to adjust MIDI values: left-drag changes a point, right-drag
draws values, and middle-click or middle-drag erases them. Press **H** to
humanize selected notes or **Q** to quantize them. The MIDI Tools strip provides
scale controls; **Hide out-of-scale** filters the visible piano rows without
removing or silencing notes outside the scale.

To correct audio pitch, stop the transport, right-click an audio clip, and
choose **Pitch Correction**. Drag selected pitch segments vertically to retune
them, or double-click a segment to snap it to the nearest semitone. Shift-click
adds segments to the selection, and **Mod+A** selects all segments. The pitch
editor has local undo and redo for correction edits; apply the correction before
returning to ordinary clip editing.

Maolan includes non-neural pitch-correction modes as well as neural analysis
and resynthesis. Neural analysis can use the FCPE pitch detector. In
resynthesis mode, the PC-NSF-HiFiGAN vocoder renders audio from the edited pitch
contour while retaining the source timbre. Model weights are downloaded when
needed. Neural pitch models require a working Vulkan GPU and have no CPU
fallback. After correcting pitch, **Export Pitch MIDI** in the clip context menu
can export the resulting pitch information as MIDI.

## Creating and changing loop, punch, and session ranges

Loop, punch, and session ranges mark different parts of the timeline. The
**loop** range repeats during playback when looping is enabled. The **punch**
range defines where punch recording takes place when punch mode is enabled.
The **session** range marks a portion of the session that can be used for
export.

Create a range by left-dragging in its lane above the tracks:

- Drag in the top ruler to create a loop range.
- Drag in the session-range lane to create a session range.
- Drag in the punch lane to create a punch range.

The current snap mode applies to the new boundaries. To move a range without
changing its length, middle-drag inside it. To change its start or end,
middle-drag near the corresponding edge. On macOS, use Option+drag in place of
middle-drag.

Creating a loop or punch range does not activate its mode. Use the loop toolbar
button to turn looping on or off, and the punch toolbar button to enable or
disable punch recording. You can adjust a range while its mode is active.

## Adding plugins to tracks and clips

Track plugins process the signal passing through a track, including its clips
and any input routed to it. Clip plugins are stored with an individual audio
clip and affect that clip rather than every clip on the track.

To add plugins to a track:

1. Double-click the track in the Workspace to open its plugin and routing
   graph.
2. Click **Plugin List**. Use the filter field to find a plugin, then select one
   or more plugins from the available formats.
3. Click **Load** to add the selected plugins to the graph.
4. Drag between compatible ports to route the track input through the plugins
   to the track output. Double-click a plugin node to open its controls.

To add plugins to an audio clip on a supported Unix build, right-click the clip
and choose **Clip Plugins**. Click **Plugin List**, select the desired plugins,
and click **Load**. Connect the clip input, plugins, and clip output through
compatible ports.

Use track plugins for processing that should apply to the whole track, and
clip plugins for processing specific to one clip. Available plugin formats
depend on the operating system: Unix supports CLAP, VST3, and LV2; macOS also
supports Audio Units; Windows supports CLAP and VST3.

## Mixing tracks

Use the mixer below the Workspace arrangement to balance the session. Track
strips provide volume faders, balance controls, meters, mute and solo controls,
and recording or monitoring controls where applicable. The Master strip controls
the hardware output. Adjust a track's fader to change its level without changing
its routing or clip gain, and use balance to position stereo output.

Use mute to silence a track and solo to isolate selected tracks while mixing.
Watch the meters and leave headroom on the Master output. You can resize the
mixer or hide the track, editor, and mixer panels to make room for the current
task.

For auxiliary routing, right-click a track and choose **Add Return** to add an
audio input or **Add Send** to add an audio output. Use Connections View to
route other tracks into the return input or route the send output to another
track or hardware destination. These ports support shared effects, parallel
processing, monitor mixes, and other custom signal paths.

On audio tracks, **Freeze** in the track context menu renders the track with its
current processing to reduce playback processing load. Choose **Unfreeze** to
restore the editable track. While a track is frozen, **Flatten** commits the
rendered result instead of keeping it as a temporary frozen state.

## Automating and modulating parameters

Automation lanes change track controls and supported plugin parameters over
time. Right-click a track and use its **Automation** submenu to show a parameter
lane. Right-drag in an empty part of the lane to draw a straight ramp between
the press and release points; click without dragging to insert one point.
Right-click a point to delete it. Use the track's automation mode control to
choose how recorded or touched controls update the automation.

Modulators generate repeating control values without drawing automation points.
Press **M** to open the Modulators pane, then click **+** to create a modulator.
Select its card, give it a name, and choose **Sine**, **Triangle**, **Saw**,
**Square**, or **Sample & Hold**. Set its phase and choose either a rate in hertz
or a tempo-synchronized musical division.

With a modulator selected, assign it from a track volume or balance control, or
from a visible automation lane for a supported parameter. Assignments can target
track volume and balance, MIDI CCs, and supported plugin parameters. Set the
minimum and maximum values in the target dialog; use **Remove** there to clear
an assignment. Assigned controls are highlighted. Modulator settings and
assignments are saved with the session.

## Choosing an export mode and range

Press **Mod+E** to open Export Settings. Choose one or more output formats:
**WAV**, **FLAC**, **MP3**, or **OGG**. Select the sample rate and the bit depth
where applicable. WAV supports 16-, 24-, and 32-bit integer PCM and 32-bit
float. For formats that support dither, choose **None**, **Rectangular**, or
**Triangular**. Then choose how Maolan should render the session:

- **Mixdown:** Render the selected hardware output channels together as one
  mixed output. Choose which `hw:out` ports to include.
- **Stems (Pre-Fader):** Render separate track outputs without the track fader
  levels. Folder stems include the mixed output of their child tracks, with the
  child-track faders still applied.
- **Stems (Post-Fader):** Render separate track outputs with track fader levels
  included, including the folder fader for folder stems.

In a stem mode, select the tracks to render. Maolan initially selects the
tracks currently selected in the Workspace, or all tracks if none are selected.
Muted tracks are skipped. Use pre-fader stems when you want to remix or process
track levels elsewhere, and post-fader stems when the exported tracks should
retain the current balance.

Choose which part of the timeline to export:

- **Session:** Use the session range.
- **Loop:** Use the loop range.
- **Punch:** Use the punch range.
- **All:** Render from the beginning through the full session content.

Create the corresponding range before choosing Session, Loop, or Punch. The
range determines the exported material; it does not change the export mode.
Optional export processing includes peak normalization to a dBFS target or
loudness normalization to a LUFS target with a true-peak ceiling. Loudness
normalization can use a true-peak limiter, and a separate master limiter with a
dBTP ceiling is also available. Enable the real-time fallback render when the
normal offline rendering path is unsuitable for the session.

Finally, choose **Export** and select where to save the rendered files.
