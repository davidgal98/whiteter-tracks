# Data model

All persistent data is plain files. Each event is one folder under `EVENTS_FOLDER`, and the folder name is the event ID. The sample events are in `back-end/resource/events/`. Their names look like dates, but the code treats them as opaque strings.

For how the server loads and serves these files, see [backend.md](backend.md).

## Terms

| Term | Meaning in this code |
|---|---|
| Plot | One detection: a position at a time, reported by one sensor |
| `system_id` | The sensor. The notebook describes it as "the id of the sensor" |
| `track_id` | A track assignment that comes with the input data |
| White track | A smoothed track created and saved by a user |
| `STN` | A grouping number within a sensor. The code does not expand the abbreviation |
| `target_id` | The simulated object that produced the plot; written by the generator |

Identify a plot by **both** `plot_id` and `system_id`. `plot_id` alone is not always unique: in event `10.10.2020`, 100 IDs occur in both sensors.

## Folder layout

```text
<EVENTS_FOLDER>/
  <event_id>/
    plots.csv                      input
    plots_correlations.csv         input, optional
    white_tracks.csv               written on save
    white_tracks_correlations.csv  written on save
    notes.json                     written on save
```

The CSV base names come from `back-end/config/app_config.yaml:9-12`. `notes.json` is hard-coded (`back-end/src/events_logic/events_api.py:86`).

A missing CSV is read as empty (`back-end/src/utils/helpers/data_utils.py:4-5`), so an event folder can load successfully and still show nothing.

## plots.csv

One row per plot. Units come from the notebook, `coordinate_transforms.py` and the generator code.

| Column | Type | Unit | Notes |
|---|---|---|---|
| `system_id` | integer | - | Sensor |
| `plot_id` | integer | - | See the note on uniqueness above |
| `t` | float | seconds | The notebook adds seconds to a start time. Relative to scenario start, not a clock time |
| `x`, `y`, `z` | float | metres | Earth-centred, Earth-fixed (ECEF) |
| `sig_x`, `sig_y`, `sig_z` | integer in the samples | metres | Standard deviation per axis. *Inference:* metres, since they are the noise added to `x`, `y`, `z` |
| `target_id` | integer | - | Simulation ground truth |
| `latitude`, `longitude` | float | degrees | Derived from `x`, `y`, `z` |
| `altitude` | float | metres | Above the WGS84 ellipsoid |
| `STN` | integer | - | 1 to 3 in the samples. The unused `Plot` dataclass declares it as a string (`back-end/src/custom_types/plot_type.py:19`) |

No schema check is made on load. The API returns whatever columns the file has, plus `track_id`.

## plots_correlations.csv

Assigns plots to existing tracks.

| Column | Type | Notes |
|---|---|---|
| `plot_id` | integer | Join key |
| `system_id` | integer | Join key |
| `track_id` | integer | 1 in every sample row |

The loader left-joins this file onto the plots (`back-end/src/events_logic/event_cache.py:48-57`). Plots without a match get `track_id = -1`, which the front end treats as "no track". If a key appeared twice here, its plot would be duplicated by the join; the samples have no duplicates.

### Two spellings of the file name

The configured name is `plots_correlations`. Several sample folders, and the notebook, use `plot_correlations.csv` instead. The loader looks only for the configured name and treats the other file as absent. No error or warning is raised, and every plot gets `track_id = -1`.

| Event | Plot rows | Correlations file | Plots with a track after loading |
|---|---|---|---|
| `10.10.2020` | 299 | `plots_correlations.csv` | 100 |
| `6.7.2004` | 199 | `plots_correlations.csv` | 100 |
| `2.2.2022` | 715 | `plot_correlations.csv`, ignored | 0 |
| `4.3.2025` | 709 | `plot_correlations.csv`, ignored | 0 |
| `9.9.1999` | 664 | `plot_correlations.csv`, ignored | 0 |
| `5.3.2025` | 693 | `plot_correlations.csv`, ignored | 0 |
| `3.3.2025` | 751 | None | 0 |

Renaming the file fixes the first three ignored cases. It does not help `5.3.2025`: none of the 100 keys in its file match a plot in that event.

## white_tracks.csv

The points of every saved track, one row per point.

| Column | Type | Unit | Notes |
|---|---|---|---|
| `altitude` | float | metres | |
| `latitude`, `longitude` | float | degrees | |
| `time` | float | seconds | Same scale as `t` in `plots.csv` |
| `id` | integer | - | White track ID, unique within the event |

The time column is `time` here but `t` in `plots.csv`.

## white_tracks_correlations.csv

Links saved tracks to the plots they were built from.

| Column | Type | Notes |
|---|---|---|
| `white_track_id` | integer | `id` in `white_tracks.csv` |
| `plot_id` | integer | |
| `system_id` | integer | Looked up on save, not taken from the request |

The front end matches on `white_track_id` (`front-end/my-app/src/hooks/useTracks.ts:56`). The sample `6.7.2004` has an older header, `track_plot_id`, and no rows. Saves to an existing file do not rewrite the header, so new links in that event come back under `track_plot_id` and the front end cannot match them.

## notes.json

An object of categories, each mapping a key to a value:

```json
{
    "white tracks notes": { "1": "fighter" },
    "Sensors that cause problems": { "2025-05-11 10:30": [1] }
}
```

| Category | Key | Value |
|---|---|---|
| `white tracks notes` | White track ID, as a string | The label chosen when the track was saved |
| `Sensors that cause problems` | Server local time, `YYYY-MM-DD HH:MM` | Array of `system_id` values |

The server writes this file but no route returns it. The sample `6.7.2004` contains a different, older shape (`"7": "Option 3"` and `event_notes`) that the current code does not produce.

## How saves are written

`POST /submit-event` calls `EventApi.close_event` (`back-end/src/events_logic/events_api.py:53-119`):

1. Load the event, possibly from the cache.
2. Take the next track ID: the highest `id` in `white_tracks.csv` plus one, or 1 (lines 122-134).
3. For each track with selected plots:
   - assign the ID and overwrite `id` on its spline points;
   - append its plot links to `white_tracks_correlations.csv` immediately;
   - write its label to `notes.json`, if it has one.
4. Append all spline points to `white_tracks.csv` in one write.
5. Write the sensor notes to `notes.json`.
6. Remove the event from the cache so that the next read sees the new files.

`plots.csv` and `plots_correlations.csv` are never modified.

Details that matter when working with the files:

- **CSV saves only append.** A header is written only if the file is new or empty (lines 163-173). Columns are not checked against the existing header, so rows with different fields are written in their own order.
- **Column order comes from the request.** The usual order, `altitude, latitude, longitude, time, id`, follows the JSON the front end received. *Library behaviour:* Flask sorts JSON keys alphabetically by default.
- **`system_id` is looked up by `plot_id` alone** (lines 147-156). When two sensors share a `plot_id`, the last matching row in `plots.csv` wins. A plot that is not in the event gets `-1`.
- **`notes.json` is rewritten in full.** Keys are replaced if they exist, so two submissions in the same minute keep only the later sensor list. Empty notes and the string `"-1"` are skipped (lines 188-189). A file with invalid JSON is replaced (lines 197-198).
- **There is no transaction or write lock.** An exception midway leaves the earlier writes in place, and simultaneous saves can pick the same track ID.
- **There is no delete or edit operation.** To undo a save, edit the files by hand and restart the server, because the cache does not notice file changes.

Because saving changes tracked sample files, check `git status` after testing.

## How the sample data is generated

`back-end/scripts/events_senario_generation/scenario_generation.ipynb` simulates targets and sensors. Line numbers below refer to the raw `.ipynb` file. *Inference:* the committed events came from this notebook or an earlier version of it; the columns and noise values match, but the current parameters do not reproduce them.

1. **Define targets and sensors** (lines 417-445). A target has a start time, position, azimuth, ground speed and vertical speed. Three sensors are defined, with these noise levels and rates:

   | Sensor | Noise x, y, z (m) | Interval |
   |---|---|---|
   | 1 | 500, 500, 500 | 1.5 s |
   | 2 | 700, 750, 600 | 3 s |
   | 3 | 600, 800, 600 | 2 s |

   Eleven targets are defined; `target_11` is left out of the scenario. The committed events contain only sensors 1 and 2.
2. **Simulate** (lines 310-349). Motion has constant acceleration, 9.8 m/s² downwards. For each target and sensor, detections begin 5 seconds after the target's start. Gaussian noise is added to each axis. No random seed is set, so every run differs.
3. **Write `plots.csv`** to `<current directory>/25.6.2025/` (lines 449-456). The folder must already exist.
4. **Add latitude, longitude and altitude** to the same file (lines 736-742).
5. **Assign `STN`** (lines 773 onwards). Each sensor's rows are cut into three equal, consecutive blocks numbered 1 to 3, with any remainder in block 3. `STN` is therefore unrelated to the target.
6. **Write correlations** (lines 797-805) from the first 100 rows, using `STN` as `track_id`.

Steps 5 and 6 write `plots.csv` and `plot_correlations.csv` to the **current directory**, not the event folder. To use a generated event:

1. Create a folder under `EVENTS_FOLDER`.
2. Move both files into it.
3. Rename `plot_correlations.csv` to `plots_correlations.csv`.

Stop before the last cell. It uses `__file__`, which a notebook does not normally define, and expects another event folder.

The simulation is not physically exact, so do not use it to judge accuracy:

- Azimuth is labelled as degrees (line 229) but passed to `cos` and `sin` as radians (line 41).
- The first ellipsoid formula has `b*2 / a*2` where squares are needed (line 130), which skews the local axes.
- A flight ends when ECEF `z` falls below its starting value (line 340). That axis runs along the Earth's rotation axis, so it is not height above ground.

Benchmark events come from a separate script, `back-end/scripts/generate_benchmark_datasets.py`. It writes the correct correlations file name, with a header only. See [performance-testing.md](performance-testing.md).
