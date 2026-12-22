# Open problems

Found by code review on 22 December 2026. Nothing here has been fixed yet.

**How checked:** *Run* means the relevant back-end code was executed on sample or test data, with newer library versions than the project pins. *Read* means confirmed in the source only. *Suspected* means plausible but unconfirmed. Nothing was tested in a browser or through a running server.

`engine/` below stands for `back-end/src/recommendation/`, and `src/` for `front-end/my-app/src/`.

## Suggested order

1. **Small fixes with a large effect:** H1 (one line), H5 (file names plus the `-1` case), H6.
2. **Prevent data loss:** H2, H3, H4, then M1 and M2.
3. **Security:** H9 and H10, before anyone runs this beyond their own machine.
4. **Add a few tests** around saving and each strategy (M19), then tackle H7 and H8.

## High

### H1. The default recommendation always fails
`engine/implementations/dbscan.py:66`. *Run.*

It calls `self.find_plot_index`, but that is an imported function, not a method, so every normal request ends in HTTP 500. `dbscan` is preselected in the app (`src/pages/Map.tsx:66`).
**Fix:** drop `self.`. With that patched in memory, the strategy ran on the four events tried. Fix M6 at the same time, because it starts to matter once this works.

### H2. Plots are confused when two sensors share a plot ID
`back-end/src/events_logic/events_api.py:147-156`, `src/hooks/usePlots.ts:27`, `src/pages/Map.tsx:234`, `src/hooks/useTracks.ts:42,72`. *Run (back end), read (front end).*

A plot is identified by `plot_id` and `system_id` together, but these places use `plot_id` alone. In sample event `10.10.2020`, 100 IDs are used by both sensors: saving three plots from sensor 1 recorded them as sensor 2. The app also hides the other sensor's plots.
**Fix:** use both fields everywhere, and save the `system_id` the client already sends. Files saved earlier may contain wrong links.

### H3. Editing an older unsaved track can destroy another one
`src/hooks/useTracks.ts:120`, `src/pages/Map.tsx:224-227`. *Read.*

Create tracks 0, 1 and 2, then edit track 0. The next index drops from 3 to 2, so saving overwrites track 2 with no warning.
**Fix:** never reuse indexes; keep the edited track's own ID.

### H4. A saved track's line and plots can disagree
`src/pages/Map.tsx:211-222`. *Read.*

The smoothed line is not cleared when the selection changes. Create a track, change the selection, save: the old line is stored with the new plots. If the selection is now empty, the server skips the track but the app reports success and clears it.
**Fix:** clear the line whenever the selection changes.

### H5. Missing track IDs, and `trackid` returning the whole event
`back-end/config/app_config.yaml:10`, `back-end/src/events_logic/event_cache.py:48-57`, `engine/implementations/recomendation_by_track_id.py:34-44`. *Run.*

The app expects `plots_correlations.csv`. Events `2.2.2022`, `4.3.2025`, `5.3.2025` and `9.9.1999` have `plot_correlations.csv`, and `3.3.2025` has neither. Every plot in those five events silently gets `track_id` -1. The `trackid` strategy treats -1 as a real track, so one selected plot returns the entire event.
**Fix:** rename the files, warn when one is missing, and ignore -1 in the strategy. Renaming does not help `5.3.2025`: none of its 100 link rows match its plots.

### H6. The event path is another developer's folder
`back-end/config/app_config.yaml:7`. *Read.*

`EVENTS_FOLDER` is an absolute Windows path, so the event list fails on any other machine until it is edited.
**Fix:** default to a path relative to the repository, with an environment-variable override.

### H7. `motion_vector` can predict backwards
`engine/implementations/motion_vector_recommendation/vector_utils.py:86-92`. *Run.*

The direction comes from an SVD, whose sign is arbitrary, and it is never compared with the direction of travel. In 73 of 557 sample windows (13%) it pointed backwards. Correcting the sign changed one result from 17 plots to 285.
**Fix:** flip the direction when its dot product with the measured velocity is negative.

### H8. `motion_vector` is too slow for large events
`engine/utils/processing/parameter_estimation_utils.py:75`, `engine/utils/compute_parameters_for_groups/compute_local_eps.py:38-40`. *Run.*

The whole plot list is rebuilt as a table for every plot, so cost grows roughly with the square of event size. Uncached: 1,000 plots 3.5 s, 2,000 plots 9.5 s, 4,000 plots 29.9 s. The 100k to 500k benchmarks are impractical.
**Fix:** build the table once, then count neighbours with the existing KD-tree.

### H9. No real access control, and saves can write outside the events folder
`src/pages/Login.tsx:56-59`, `back-end/src/server/class_main.py:15`, `back-end/src/events_logic/events_api.py:83-86`. *Read; writing outside the folder was run.*

- The login name and password are in the browser code, no page checks for a login, and the server checks nothing.
- The server accepts cross-origin requests from any website.
- `/submit-event` uses `event_id` as a path unchecked, so `../../other` writes files into any existing folder the server can write to.

**Fix:** reject event IDs that are not direct children of the events folder, limit CORS to the front end's address, and add server-side authentication before sharing access.

### H10. The TLS private key is in git
`back-end/resource/key.pem`. *Confirmed as tracked; not opened.*

Anyone with the repository can impersonate the server to someone who trusted its certificate.
**Fix:** generate a new pair outside git, ignore it, and stop trusting the old certificate. Deleting the file leaves it in history.

## Medium

### Saving and loading

| ID | Problem | Where | Checked |
|---|---|---|---|
| M1 | Saves are not all-or-nothing. If a later track is malformed, earlier links are already written, and a retry writes them again. | `back-end/src/events_logic/events_api.py:93-117` | Run |
| M2 | Closing an event twice during a slow save can send it twice and duplicate rows. Two simultaneous saves can also take the same track ID. | `src/hooks/useTrackMutations.ts:44`, `back-end/src/events_logic/events_api.py:88-119` | Read |
| M3 | A track with plots but no line points saves only its links, so its ID is reused by the next save. | `back-end/src/events_logic/events_api.py:97-104` | Run |
| M4 | Input is not validated. A line point with an extra field makes the event impossible to open afterwards. The current UI does not send one. | `back-end/src/events_logic/events_api.py:163-173` | Run |
| M5 | Event `6.7.2004` uses an old column name, `track_plot_id`, so its saved plots cannot be matched to tracks. | `back-end/resource/events/6.7.2004/white_tracks_correlations.csv:1` | Run |

### Recommendations and smoothing

| ID | Problem | Where | Checked |
|---|---|---|---|
| M6 | The `eps` cache key omits positions and times, so different plot sets can share a result (3244.7 returned instead of 3000). | `engine/utils/helpers/make_hashable_kay.py:21-29` | Run |
| M7 | `motion_vector` can drift onto another target, never looks backwards in time, and keeps rejected clusters whose IDs block valid ones. Fixing H7 does not cure the drift. | `engine/implementations/motion_vector_recommendation/recommendation.py:119-141,238-279` | Run |
| M8 | Plots with equal times are dropped before smoothing. In `3.3.2025`, 242 linked plots have only 164 distinct times. | `back-end/src/utils/smooth_track/spline_processing.py:54-55` | Read |
| M9 | `MAX_CLUSTERING_EPSILON` is not a maximum: a 3.5 multiplier is applied after it. | `engine/utils/processing/parameter_estimation_utils.py:85-88` | Run |
| M10 | `v_avg` is a density formula, not a speed, so dense areas may merge plots far apart in time. The effect on quality is suspected. | `engine/utils/math/distance_metrics.py:156` | Read |

### User interface

| ID | Problem | Where | Checked |
|---|---|---|---|
| M11 | Recommendations replace the selection. An empty result silently clears it, and results can include plots already in a saved track. | `src/hooks/useTrackMutations.ts:67-69` | Read |
| M12 | Saved and unsaved tracks share an ID space, so showing one can hide the other. | `src/hooks/useTracks.ts:79,94` | Read |
| M13 | Editing a track discards the current selection and the track's tag without asking. | `src/hooks/useTracks.ts:108-122` | Read |
| M14 | The map opens empty: the slider starts at 0 and every sample event starts at 5. | `src/pages/Map.tsx:47` | Read, data checked |
| M15 | If the config request fails, the whole map screen is blocked, and Retry reloads the event instead of the config. | `src/pages/Map.tsx:360-368` | Read |
| M16 | After changing the colour mode, double-clicking a selected plot uses the old mode. Highlighted plots can also bypass the "already in a track" check. | `src/pages/Map.tsx:320`, `src/hooks/usePlots.ts:23` | Read |

### Tooling and project health

| ID | Problem | Where | Checked |
|---|---|---|---|
| M17 | The "first render" timing does not cover a full render. The slider starts at 0, where a benchmark dataset shows only one plot. | `src/pages/Map.tsx:112-115,478`, `back-end/scripts/generate_benchmark_datasets.py:74` | Read |
| M18 | The scenario notebook has geometry errors (degrees used as radians, a wrong eccentricity formula) and writes a file name the app ignores. | `back-end/scripts/events_senario_generation/scenario_generation.ipynb` | Read |
| M19 | There are no automated tests or CI. ESLint covers only `.js` and `.jsx`, and no script runs the type checker. | `front-end/my-app/eslint.config.js:10` | Read |
| M20 | `requirements.txt` pins the Windows-only `pywin32`, so installing on Linux or macOS fails. | `requirements.txt` | Read |
| M21 | The server address is hard-coded to `https://127.0.0.1:5000`. | `src/API/apiServer.ts:6` | Read |
| M22 | An unknown event, missing field or malformed JSON all return 500 instead of 404 or 400. | `back-end/src/server/routes.py:139,168,201,234` | Read |
| M23 | Slider moves and hovering re-filter and rebuild large lists, and the full event response is always logged. The impact was not measured. | `src/pages/Map.tsx:105-115,268`, `src/API/apiServer.ts:46` | Read |

## Low

**Back end**
- Problem-sensor notes saved in the same minute overwrite each other (`back-end/src/events_logic/events_api.py:117`).
- A corrupt `notes.json` is silently replaced (`back-end/src/events_logic/events_api.py:197-198`).
- Broken YAML is printed and ignored, then fails later as an unrelated error (`back-end/src/config/config_loader.py:14-16`).
- `/config` exposes the local event path (`back-end/src/server/routes.py:73-74`).
- A load that overlaps a save can put old data back in the cache (`back-end/src/events_logic/event_cache.py:29-67`).
- The smoothing docstrings describe the factor backwards: 0 gives a straight line, 1 passes through every point (`back-end/src/utils/smooth_track/spline_processing.py:14,48`).

**Recommendations**
- An event without plots returns 500 in `dbscan` and `motion_vector`; so does a selected plot without an `STN` in `stn`.
- The adaptive DBSCAN never reports noise (`engine/utils/clustering/custom_adaptive_dbscan.py:67`).
- `MIN_VALID_CLUSTER_SIZE: 7` really requires 8 (`engine/implementations/motion_vector_recommendation/validation.py:4`).
- Several constants have no effect. See the [constants tables](recommendation-engine.md#13-constants).
- Two functions are never called: `estimate_clustering_radius` and `calculate_average_velocity`.
- Debug `print` calls remain throughout.

**Front end**
- In event search, Enter opens the first result even when another is highlighted, and results cannot be reached by keyboard (`src/pages/EventsPage.tsx:96-109`).
- Arrow keys tilt the map even while adjusting a slider or field (`src/hooks/useMapViewState.ts:80-105`).
- Clicking two different plots within 300 ms counts as a double-click (`src/pages/Map.tsx:156`).
- After a reload, plots of unsubmitted tracks reappear as unassigned (`src/hooks/usePlots.ts:128`).
- The strategy dialog says the default is trackId; it is `dbscan` (`src/components/chooseRecommendationTypeModal.tsx:48`).
- Event names containing `#`, `?` or `%` do not open (`src/API/apiServer.ts:33`).
- Work that no longer fits in `localStorage` stops being saved, with only a console message (`src/hooks/usePersistentState.ts:16-20`).
- There is no logout, no 404 page, and no message when the Mapbox token is missing.
- Login fields have no labels, and Enter does not submit (`src/pages/Login.tsx:68-82`).
- Exported performance CSV breaks on commas in metadata (`src/utils/perfUtils.ts:140`).
- Unused: `useDoubleClick.ts`, four style sheets (`allStyles.css`, `App.css`, `controlers.css`, `trackSlider.css`) and about ten packages, including `three`, `lodash`, `axios` and `@turf/turf`.
- One TODO remains, about showing STNs (`src/components/Sidebar.tsx:6`).

**Documentation**
- `README.md`, `performance_testing_guide.md` and `back-end/docs/flask_overview.md` contain wrong commands, paths or endpoints. See [getting started](getting-started.md#where-the-other-docs-are-wrong) and the [API reference](backend.md#api-reference).

## Looks like a bug, probably is not

`handleSubmitNotes` (`src/pages/Map.tsx:100-103`) sets the notes and submits immediately, which looks as if old notes would be sent. Reading the installed versions of React and React Query suggests the new notes are used. It is fragile; passing the notes directly to the request would be safer.

## Not checked

- Behaviour in a real browser, and measured front-end performance.
- The type checker and linter, because Node.js was not available.
- The server over HTTP, and the smoothing code.
- Anything with the exact library versions the project pins.
