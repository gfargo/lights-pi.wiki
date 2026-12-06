# Running a Show

How to go from a rig of fixtures to a show you can run from an iPad, using
the pieces Lights Pi has: the Stage plan, scenes, palettes, effects, cue
stacks or cue lists, the pre-show check and show mode.

## 1. Place and group the fixtures

On the **Stage** tab, set the room's size and drag each fixture to where it
hangs. Select a few and press **Make group** ("front", "back", "sides").
Groups let commands, palettes and effects aim at part of the rig, and the
Stage order is the direction effects travel across the room.

## 2. Build the looks

A look is what the rig shows at one moment. Make them any way you like:

- **Scenes** on the **Scenes** tab. Recall one, ask the command bar for one
  ("warm amber wash on the front, deep blue on the back"), or set the
  **Console** faders by hand, then press **Save current look**. A scene's
  menu has **Update from current look** to re-record it and **Fade-in
  time…** to set how long it takes to fade in.
- Recalling a scene crossfades from what's on: over the scene's own fade-in
  by default, or pick a time (or **Snap**) with the **Fade** picker on the
  Scenes tab.
- **Blind:** switch the Console to **Blind** to build a look without the
  rig changing. Save it as a scene, record it into a cue stack, or press
  **Show on rig** when you're ready.
- **Palettes** on the **Cue lists** tab: a named colour, intensity or full
  look for some fixtures ("Warm wash", "Half front"). Cues that use a
  palette follow it, so changing it once changes every cue. See
  [Cue Stacks and Show Mode](https://github.com/gfargo/lights-pi/wiki/Cue-Stacks-and-Show-Mode).

## 3. Put them in order

Pick the kind of running order that suits the show:

- **Cue stack**: numbered cues the operator takes one at a time with **GO**,
  each with a fade, an optional separate fade-out, a delay, and a follow
  that fires the next cue by itself. For theatre, talks and anything that
  waits for a person. See [Cue Stacks and Show Mode](https://github.com/gfargo/lights-pi/wiki/Cue-Stacks-and-Show-Mode).
- **Cue list**: cues at fixed times that run by themselves once started.
  For a song, a video or a pre-recorded show. See
  [Cue lists and the timeline](#cue-lists-and-the-timeline) below.

## 4. Add movement

**Effects** on the **Tools** tab put movement on top of a look: a dimmer
wave across the front, a rainbow on the back, a pulse on the beat. Cues can
start and stop them: in a cue stack, each cue has "On GO, start effect" and
"and stop"; in a cue list, add a **Start effect** or **Stop effect** cue. See [Effects](https://github.com/gfargo/lights-pi/wiki/Effects).

## 5. Check the rig before doors

**Diagnostics → Pre-show check** gives one verdict: DMX interface, QLC+
link, power, temperature, services, Wi-Fi, and a fixture walk where you
flash each fixture and mark it. Then **Save snapshot** keeps the whole show
in one file, so you can get back to exactly this if anything is changed
during the run. See [Pre-Show Check](https://github.com/gfargo/lights-pi/wiki/Pre-Show-Check).

## 6. Run it

Open **Show mode** (`/show`) on the iPad: the current and next cue with
their notes, a big GO, Back and Blackout, a loud banner if the Pi stops
answering, and the screen kept awake. It runs a cue stack (GO takes the
next cue) or a timed cue list (the big button is GO, PAUSE and RESUME, with
a countdown to the next cue). GO can also come from a MIDI foot
pedal ([MIDI](https://github.com/gfargo/lights-pi/wiki/MIDI)), a Bluetooth page-turner, or QLab over OSC
([OSC](https://github.com/gfargo/lights-pi/wiki/OSC)).

## Cue lists and the timeline

A cue list is a set of cues at fixed times: a scene (with its own fade
time), a palette, a chase, start or stop an effect, blackout, or any action
(strobe, fade). **Go** runs it from the top;
the server keeps the time, so it runs on even if the browser closes.

- **Edit** opens the timeline. Drag cues to re-time them, Shift-click to
  move several, right-click or long-press to edit, duplicate or delete.
- **↶ Undo** and **↷ Redo** (⌘/Ctrl Z, ⇧⌘/Ctrl Z) step back and forward
  through your edits, one at a time. **Revert** goes back to the last save
  and can be undone too.
- Attach the show's audio to see its waveform under the cues. The browser
  works out the waveform, so the file never goes to the Pi.
- Click or drag along the ruler to preview that moment on the rig. Untick
  **Preview on the rig** to move the cursor without changing the lights.
- **▶ From 2:30** starts from the point you clicked; the look for that
  moment comes on first. **Pause** holds the look and the time; **Resume**
  carries on from there.
- To follow another app's playhead (QLab, a DAW), send
  `/cue_list/<name>/time <seconds>` over OSC a few times a second. Scrubbing
  the source moves the lights, and the list holds when the messages stop.
  See [OSC](https://github.com/gfargo/lights-pi/wiki/OSC).

### Keyboard shortcuts

In the timeline (press **?** there for this list). Keys are ignored while
you type in a field, so Space still types.

| Key | Does |
|---|---|
| Space | Play or pause. With the virtual rig open: the preview and the song. With the cue list running on the rig: pause or resume it. Otherwise: open the virtual rig and play from the cursor. Space never starts the cue list on the rig; that's **Go**. |
| ← → | Move the cursor one snap step (Shift: ×10). With cues selected, move them. |
| [ ] | Previous / next cue: selects it and moves the cursor there |
| Home / End | Cursor to the start / end |
| N | New cue at the cursor |
| P | Preview the selected cue |
| Delete / Backspace | Delete the selected cues |
| ⌘/Ctrl D | Duplicate the selected cues |
| ⌘/Ctrl A | Select every cue |
| ⌘/Ctrl S | Save |
| ⌘/Ctrl Z | Undo the last change (also the **↶ Undo** button). Works back past a save; a text field keeps its own ⌘Z. |
| ⇧⌘/Ctrl Z, Ctrl Y | Redo (**↷ Redo**) |
| + − F | Zoom in, out, fit |
| V | Open or close the virtual rig |
| Enter | Select the focused cue (Shift: add it to the selection) |
| Esc | Close the menu, then clear the selection, then close the virtual rig, then the timeline |
| ? | Show the shortcut list |

The buttons' tooltips show their keys too.
