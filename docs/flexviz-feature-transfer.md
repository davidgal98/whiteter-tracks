# Features to bring into FlexViz

Which parts of Track Whitener are worth adding to the Data Whiter in FlexViz, a separate dashboard project. Written on 22 December 2026. This is a proposal: nothing here has been built.

## Summary

- **Bring over suggesting plots to add to a white track.** The Data Whiter can remove plots in bulk, but adding is one Shift+click at a time.
- **Then keep work safe:** save and resume edits, and keep several white tracks in one session.
- **Take the ideas, not the code.** The Data Whiter is already ahead on smoothing, statistical distance, editing and undo, and the recommendation code here is too slow and unreliable to reuse.

**Scope decision:** work always starts from an existing base track. Plots that were never part of any track can be added to it. Creating a track with no base track is out of scope.

## Features, in suggested order

| # | Feature | Value | Effort | Depends on |
|---|---|---|---|---|
| 1 | Suggest plots to add | High | Medium | - |
| 2 | Save and resume edits | High | Medium | Design with 3 |
| 3 | Several white tracks per session | High | Medium to high | Design with 2 |
| 4 | Hide plots already in a finished track | High | Low to medium | 3 |
| 5 | Track tag, notes and problem sensors | Medium | Low | - |
| 6 | Extend a track past its ends | Medium to high | High | 1 |

Value and effort are estimates from reading the code.

### 1. Suggest plots to add

**Here:** the user selects some plots, picks a strategy and gets a larger selection back. The result replaces the selection, with no preview, score or undo.

**In FlexViz:**

- Start from the base track and find unmarked plots within a chosen statistical distance of it.
- Include plots that belong to no track. Show separately any that belong to another track, so they are not taken by accident.
- Preview the candidates as rings in their own colour, with a count per sensor.
- Let the user drop single candidates, then Add or Discard the rest.
- Make each Add undoable.

**Watch out for:**

- **Undo.** Undoing a bulk removal restores an earlier snapshot of the edits, so it would silently drop plots added since. Adds and removals should share one stack of layers.
- **Data size.** The FlexViz demo has about 1.58 million plots. Filter candidates in the database, not in Python.
- **Missing covariance.** External reports have none, so they need a different rule or must be left out.

### 2. Save and resume edits

**Here:** unsaved tracks and the current selection survive a page reload, through browser storage.

**In FlexViz:** save the edits, removal layers and smoother settings on the server, and offer to resume them. Today it saves its results, but only the sensor biases can be loaded back.

### 3. Several white tracks per session

**Here:** the user can finish one track, start the next, show several together and submit them all at once.

**In FlexViz:** keep each track's edits when the user switches, and list the tracks with their status, colour and visibility. Today switching tracks discards the edits. Identify each track by its own ID, never by a reusable index; that mistake causes H3 in [Open problems](open-problems.md).

### 4. Hide plots already in a finished track

**Here:** saving a track removes its plots from the map, so what is left stands out.

**In FlexViz:** offer this as a switch. Also warn, without blocking, when a plot is already in another white track. Identify plots by sensor and plot ID together; using the plot ID alone causes H2 in [Open problems](open-problems.md).

### 5. Track tag, notes and problem sensors

**Here:** each track can have a tag, and closing an event asks which sensors caused problems. Neither is shown again afterwards.

**In FlexViz:** store a tag, a free-text note, the problem sensors and a draft or done status with the white data, and show them again on reload.

### 6. Extend a track past its ends

**Here:** the `motion_vector` strategy predicts where the object goes next, absorbs the matching plots and repeats.

**In FlexViz:** do this in both directions, using the measured velocities, with a search area that grows as the prediction becomes less certain. This covers plots outside the base track's time span, where statistical distance is not available.

## Smaller ideas

- **Time playback** with a trailing window, to separate crossing objects. The slider here only shows everything up to a chosen time. Easy for overlays, costly for the full plot layer.
- **Add a plot's whole group**, the reverse of removing whole systems. Leave out "no track" values such as `-1`.

## What to leave behind

| Part | Why |
|---|---|
| `dbscan` strategy | Always fails as written (H1), and its distance formulas depend on local plot density, not measurement error |
| `motion_vector` code | Slow, and can predict backwards |
| Custom DBSCAN | Never marks noise, and results depend on row order; scikit-learn has a standard version |
| Smoothing spline | Unweighted, with no uncertainty estimate |
| CSV storage | Saves can be interrupted or collide |
| 3D map, login, event search | Not needed in FlexViz |

### How the strategies performed

Run on the seven sample events, with five consecutive plots per object as the starting selection. Precision is the share of returned plots that belong to the right object, including the starting plots.

| Starting point | Strategy | Precision | Share of the object's plots found |
|---|---|---|---|
| Middle of the track | `motion_vector` | 1.00 | 0.51-0.66 |
| Middle of the track | `dbscan`, crash patched | 1.00 | 0.26-0.51 (one event not recorded) |
| Start of the track (3 events, 10 objects) | `motion_vector` | 0.03-0.11 on 4 of the 10 | Not recorded |
| Start of the track (3 events, 10 objects) | `dbscan`, crash patched | 0.33-1.00 | 0.02-0.20 |

`motion_vector` took about 3-6 seconds per call on roughly 700 plots. These events are small, with one to four objects and no clutter, so expect worse results on dense data.

## Testing the suggestions

- Use data with known answers: crossing objects, several sensors, clutter, and starting points at the start, middle and end of a track.
- Report precision and the share of plots found, not only speed.
- Include plots that belong to no track. The default FlexViz demo data has none, so generate it with an untracked fraction.

## How this was checked

Both projects were reviewed by reading their code. The strategies were run directly on the sample events, using newer library versions than this project pins. Neither app was launched.
