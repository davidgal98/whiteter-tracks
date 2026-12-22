# Back end: server, API and data access

The back end is a small Flask application. It lists and loads recorded events from CSV files, turns selected plots into a smoothed track, runs a recommendation strategy, and writes finished tracks back to the event folder. There is no database and no authentication; the file system is the only store.

This page covers the server. The files themselves are described in [data-model.md](data-model.md).

Statements marked *Inference* or *Library behaviour* are not visible in this repository's code and were not run against a live server.

## Module map

| Path | Responsibility |
|---|---|
| `back-end/src/app.py` | Entry point: builds `MainClass` and calls `run()` (`back-end/src/app.py:3-5`) |
| `back-end/src/server/class_main.py` | Creates the Flask app, enables CORS, injects `EventApi` into `Routes`, starts HTTPS |
| `back-end/src/server/routes.py` | All eight HTTP routes, as closures inside `Routes.setup_routes` |
| `back-end/src/server/error_handling.py` | `handle_error`: the common JSON error response |
| `back-end/src/server/templates/home.html` | Status page served at `/` |
| `back-end/src/events_logic/abstract_events_api.py` | `AbstractEventsAPI`, the interface the routes depend on |
| `back-end/src/events_logic/events_api.py` | `EventApi`: list, read and save events on disk |
| `back-end/src/events_logic/event_cache.py` | `load_event` and `clear_event`: CSV loading, `track_id` join, in-memory cache |
| `back-end/src/config/config_loader.py` | Reads the YAML configuration |
| `back-end/src/custom_types/` | Dataclasses: `Event`, `EventWithWhiteTracks`, `Plot`, `TimedPoint` |
| `back-end/src/enums/event_data_keys.py` | `EventDataKey`: the numeric keys 1, 2, 3 of the event response |
| `back-end/src/utils/smooth_track/spline_processing.py` | Smoothing spline |
| `back-end/src/utils/math/coordinate_transforms.py` | ECEF to latitude/longitude/altitude |
| `back-end/src/utils/helpers/data_utils.py` | `safe_csv_read`: an empty DataFrame when the file is missing |
| `back-end/src/recommendation/` | Recommendation strategies, documented separately |

`EventWithWhiteTracks` is the object passed around internally: the event ID plus three pandas DataFrames (`back-end/src/custom_types/event_data_type.py:4-12`). The `Plot` dataclass is exported but not used by the back-end code, which handles plots as DataFrame rows or dictionaries. `TimedPoint` is used by the motion-vector strategy.

## Startup and configuration

Run `python src/app.py` from `back-end/`. The certificate paths are built from the current working directory (`back-end/src/server/class_main.py:8-10`), whereas the YAML paths are relative to the source file and work from anywhere (`back-end/src/config/config_loader.py:5-7`).

1. Importing the modules loads the configuration once (`back-end/src/config/config_loader.py:28-29`).
2. `MainClass` creates the Flask app and calls `CORS(self.app, supports_credentials=True)` without an origin list (`back-end/src/server/class_main.py:14-15`). *Library behaviour:* Flask-CORS then accepts every origin.
3. It creates one `EventApi` and registers the routes (`back-end/src/server/class_main.py:18-19`).
4. `app.run` starts with `resource/cert.pem` and `resource/key.pem`, and no host or port (`back-end/src/server/class_main.py:22`). *Library behaviour:* Flask's development server therefore listens on `127.0.0.1:5000`. The URL is `https://`, which matches the front end's base URL (`front-end/my-app/src/API/apiServer.ts:6`).

### Application settings

`back-end/config/app_config.yaml`:

| Key | Used for |
|---|---|
| `RECOMMENDATIONS_NAMES` | Strategy names offered by the front end. The back end validates against its own map (`back-end/src/recommendation/recomendations_manager.py:7-12`), so the two lists must be kept in step by hand |
| `TAGS_FOR_WHITE_TRACK` | Labels offered when saving a track (`front-end/my-app/src/components/saveTrackModal.tsx:19-20`); not validated by the server |
| `SAMPLING_RATE_PER_SECOND_FOR_SPLINE` | Spline output density (currently 10) |
| `EVENTS_FOLDER` | Folder holding one sub-folder per event. The committed value is an absolute path on one developer's machine, so change it locally |
| `PLOTS_FILE_NAME`, `PLOTS_CORRELATIONS_FILE_NAME`, `EVENTS_TRACKS_FILE_NAME`, `EVENTS_PLOTS_TRACK_CORRELATION_FILE_NAME` | CSV base names, without `.csv` |

### Constants

Every `*.yaml` file in `back-end/config/constants/` is merged into one flat dictionary (`back-end/src/config/config_loader.py:18-25`). Key names must be unique across files: a repeated key is overwritten by whichever file is read later, and `glob` order is not fixed. The server uses `EVENTS_CACHE_MAXSIZE` from `general.yaml`; the rest belong to the recommendation code.

### How changes take effect

| Accessor | Reads | Picks up edits without a restart |
|---|---|---|
| `get_app_config_value` | Copy loaded at import (`back-end/src/config/config_loader.py:35-36`) | No |
| `get_constants_config_value` | Copy loaded at import (`back-end/src/config/config_loader.py:38-39`) | No |
| `load_app_config` | The file, on each call (`back-end/src/config/config_loader.py:32-33`) | Yes; used by `/` and `/config` |

After an edit, `/config` can thus show values the running server is not yet using. Restart after any change.

A missing or invalid YAML file does not stop startup by itself: the loader prints a message and returns `{}` (`back-end/src/config/config_loader.py:14-16`). The failure appears later, when a value turns out to be `None`. The back end reads no environment variables and no `.env` file.

## Request lifecycle

```mermaid
sequenceDiagram
    participant UI as Front end
    participant R as routes.py
    participant E as EventApi
    participant C as event_cache
    participant D as Event folder
    UI->>R: GET /api/get-event/ID
    R->>E: get_event_data(ID)
    E->>C: load_event(ID)
    alt not cached
        C->>D: read up to four CSV files
        C->>C: join track_id onto plots, then cache
    end
    C-->>E: EventWithWhiteTracks
    E-->>R: record lists under keys 1, 2, 3
    R-->>UI: JSON and timing headers
    UI->>R: POST /submit-event
    R->>E: close_event(ID, tracks, notes)
    E->>C: load_event(ID)
    E->>D: append correlations, tracks and notes
    E->>C: clear_event(ID)
    R-->>UI: success message
```

`/creat-track` does not touch the event folder: it works only on the plots in the request. `/get-recommendation` calls a strategy, which loads the event through the same cache.

## Event cache

`load_event(event_id)` (`back-end/src/events_logic/event_cache.py:14-69`) does the following:

1. Returns the cached object if there is one.
2. Raises `FileNotFoundError` if `EVENTS_FOLDER/event_id` does not exist.
3. Reads the four CSV files. A missing file becomes an empty DataFrame, not an error (`back-end/src/utils/helpers/data_utils.py:4-5`).
4. Left-joins `track_id` onto the plots by `plot_id` and `system_id`. Unmatched plots get `-1`; without a usable correlations file, all plots do (lines 48-57).
5. Caches and returns the result.

Points to know when changing this code:

- It is a least-recently-used cache with room for `EVENTS_CACHE_MAXSIZE` events, currently 20 (`back-end/config/constants/general.yaml:3`). The inline comment says 10 (line 11).
- Entries do not expire. Files edited by hand while the server runs stay invisible until the event is evicted, saved through `/submit-event`, or the server restarts.
- The lock protects only the dictionary operations. Two simultaneous first requests can both read the files, and saves are not serialised.
- The cached object is shared, not copied. Callers that modify a DataFrame must copy it first, as `close_event` does (`back-end/src/events_logic/events_api.py:89`).
- `close_event` clears the entry only when it finishes without an exception (`back-end/src/events_logic/events_api.py:119`).

## Error handling

Every route except `/health` wraps its body in `try/except` and returns `handle_error` output (`back-end/src/server/error_handling.py:23-31`):

```json
{
  "success": false,
  "error": { "type": "FileNotFoundError", "message": "Event 'x' not found" }
}
```

`type` is the Python exception class name. The error is also printed to the console, without a traceback. The front end turns the body into `[type] message` (`front-end/my-app/src/utils/apiErrorHandler.ts`).

| Status | When |
|---|---|
| 400 | `ValueError` in the three POST routes; `RuntimeError`, `TypeError` or `ValueError` in `/api/events` |
| 500 | Everything else |

Consequences:

- An unknown event is 500, not 404.
- A missing field raises `KeyError`, so it is 500.
- *Library behaviour:* malformed JSON or a wrong content type raises a Werkzeug HTTP exception inside the `try` block. The generic handler catches it and returns 500 rather than Werkzeug's 400 or 415.
- A URL that matches no route never reaches `handle_error` and gets Flask's HTML 404 page.

## Track smoothing

`/creat-track` calls `generate_smoothed_track_from_plots` (`back-end/src/utils/smooth_track/spline_processing.py:8-35`):

1. Sort the plots by `t`.
2. Keep one plot per distinct `t`; others with the same time are dropped, even if they come from a different sensor (lines 54-55).
3. Fit one smoothing spline to `x`, `y` and `z` as functions of time, using `csaps` (line 57).
4. Sample it at `int((max_t - min_t) * SAMPLING_RATE_PER_SECOND_FOR_SPLINE)` evenly spaced times, both ends included (lines 59-62). The step is therefore slightly more than 0.1 s at the current rate. A span under 0.1 s gives no points.
5. Convert each point to latitude, longitude and altitude.

*Library behaviour:* the `csaps` smoothing parameter runs from 0 (least-squares straight line) to 1 (a curve through every point). The docstrings in this module say larger values are smoother, which is the reverse. The UI sends 0 to 1 and starts at 0 (`front-end/my-app/src/components/createTrackSlider.tsx`); the route uses 0.8 if the field is absent (`back-end/src/server/routes.py:158`).

The uncertainty columns `sig_x`, `sig_y` and `sig_z` are not used as weights.

## Coordinate transforms

`convert_ecef_to_lla` (`back-end/src/utils/math/coordinate_transforms.py:10-22`) uses one shared `pyproj` transformer from EPSG:4978 (Earth-centred, Earth-fixed metres) to EPSG:4326. With `always_xy=True` the library returns longitude first; the function reorders to `(latitude, longitude, altitude)`. Latitude and longitude are in degrees, altitude in metres. Only smoothed tracks are converted at run time. Plots already carry both coordinate sets in `plots.csv`.

## API reference

Base URL: `https://127.0.0.1:5000`. Successful JSON responses have the form `{"success": true, "data": ...}` unless noted. Common failures are described under [Error handling](#error-handling).

| Method | Path | Front-end function |
|---|---|---|
| GET | [`/`](#get-) | None; for use in a browser |
| GET | [`/health`](#get-health) | None; called by the `/` page |
| GET | [`/config`](#get-config) | `fetchConfig` |
| GET | [`/api/events`](#get-apievents) | `fetchEvents` |
| GET | [`/api/get-event/<event_id>`](#get-apiget-eventevent_id) | `fetchEventPlots` |
| POST | [`/creat-track`](#post-creat-track) | `submitPlots` |
| POST | [`/get-recommendation`](#post-get-recommendation) | `getRecommendation` |
| POST | [`/submit-event`](#post-submit-event) | `sentEventTracks` |

The front-end functions are in `front-end/my-app/src/API/apiServer.ts`. Paths and body fields there match these routes. `back-end/docs/flask_overview.md` is out of date: it lists `/create-track`, `POST /api/events` and `GET /api/events/<id>`, none of which exist. The real path is spelled `/creat-track`.

### GET /

HTML page showing the number of events, their IDs, all application settings and a live status light that polls `/health` every 10 seconds. Source: `back-end/src/server/routes.py:27-49`. A missing events folder gives a JSON 500.

### GET /health

Returns `{"status": "ok"}` with 200, without a `success` field. It checks neither configuration nor the events folder. Source: `back-end/src/server/routes.py:51-61`.

### GET /config

Returns the whole of `app_config.yaml` under `data`, including the local path in `EVENTS_FOLDER`. If the file cannot be read, the response is still a success with an empty object. Source: `back-end/src/server/routes.py:63-76`. Caller: `front-end/my-app/src/hooks/usePlots.ts:93`.

### GET /api/events

Returns the names of all sub-folders of `EVENTS_FOLDER`, unsorted and without checking their contents. Source: `back-end/src/server/routes.py:78-105`. Caller: `front-end/my-app/src/pages/EventsPage.tsx:29`.

```json
{ "success": true, "data": ["3.3.2025", "6.7.2004"] }
```

| Error | Status |
|---|---|
| No sub-folders (`No events found`) | 400 |
| `EVENTS_FOLDER` does not exist | 500 |

### GET /api/get-event/&lt;event_id&gt;

`event_id` is the folder name. Source: `back-end/src/server/routes.py:107-140`. Caller: `front-end/my-app/src/hooks/usePlots.ts:86`.

```json
{
  "success": true,
  "data": {
    "1": [{ "system_id": 1, "plot_id": 1001, "t": 5.0, "track_id": -1 }],
    "2": [{ "altitude": 4356.7, "latitude": 31.59, "longitude": 34.42, "time": 5.0, "id": 1 }],
    "3": [{ "white_track_id": 1, "plot_id": 1512, "system_id": 1 }]
  }
}
```

The plot record is shortened here: it has every `plots.csv` column plus `track_id`. Key `1` holds plots, `2` saved white-track points and `3` white-track-to-plot links (`back-end/src/enums/event_data_keys.py:3-6`). Lists `2` and `3` are empty when nothing has been saved. The response is not paginated.

`X-Backend-Load-Time-Ms` and `X-Backend-Serialize-Time-Ms` report time in the handler; the front end reads them for performance measurements.

| Error | Status |
|---|---|
| Unknown event | 500 |
| Unreadable CSV | 500 |

### POST /creat-track

Previews a track. Nothing is saved. Source: `back-end/src/server/routes.py:142-169`. Caller: `front-end/my-app/src/hooks/useTrackMutations.ts:32`.

| Body field | Type | Notes |
|---|---|---|
| `data` | array of plots | Required, non-empty. Each needs `t`, `x`, `y`, `z`; other fields are ignored |
| `smoothingFactor` | number | Optional, default 0.8 |

`data` in the response is an array, not the `splinePoints` object described in the route's docstring:

```json
{ "success": true, "data": [{ "latitude": 31.59, "longitude": 34.42, "altitude": 4356.7, "time": 5.0 }] }
```

| Error | Status |
|---|---|
| Empty or missing `data` (`No plots received`) | 400 |
| `ValueError` from the spline library, for example an out-of-range factor (*library behaviour*) | 400 |
| A plot without `t`, `x`, `y` or `z` | 500 |

The UI requires four plots (`front-end/my-app/src/pages/Map.tsx:204`); the server does not enforce a minimum of its own.

### POST /get-recommendation

Suggests plots that belong with the selected ones. Source: `back-end/src/server/routes.py:204-235`. Caller: `front-end/my-app/src/hooks/useTrackMutations.ts:66`.

| Body field | Type | Notes |
|---|---|---|
| `plots` | array of plots | Selected plots; the fields needed depend on the strategy |
| `eventId` | string | Event folder name |
| `recommendationType` | string | `stn`, `trackid`, `dbscan` or `motion_vector`; case-insensitive |

`data` in the response is an array of full plot records, not the `recommendedTracks` object in the docstring. `dbscan` and `motion_vector` add `cluster`, `v_avg` and `eps`.

| Error | Status |
|---|---|
| Empty `plots` with a type given (`No data received`) | 400 |
| Missing or unknown type | 400 |
| `trackid` on an event with no plots | 400 |
| `recommendationType` is `null` | 500 |
| Unknown event | 500 |

### POST /submit-event

Saves the user's tracks and notes. Despite the UI label "Close Event", no closed state is recorded; the event can be opened and submitted again. Source: `back-end/src/server/routes.py:171-202`. Caller: `front-end/my-app/src/hooks/useTrackMutations.ts:46`.

| Body field | Type | Notes |
|---|---|---|
| `event_id` | string | Event folder name. Note the spelling: `eventId` in `/get-recommendation` |
| `tracks` | object | Required, non-empty. The keys are ignored; the server assigns new IDs |
| `notes` | array of numbers | IDs of problematic sensors. The docstring calls it a string |

Each value in `tracks`:

| Field | Type | Notes |
|---|---|---|
| `selectedPlots` | array of plots | Only `plot_id` is used. An empty list skips the whole track |
| `splinePoints` | array of points | Saved with all fields sent; `id` is replaced |
| `trackNote` | string or null | Optional label |

```json
{ "success": true, "message": "Tracks and notes saved successfully!" }
```

| Error | Status |
|---|---|
| Empty or missing `tracks` (`No tracks provided`) | 400 |
| Unknown event | 500 |
| A selected plot list without `plot_id` | 500 |

The files are written one after another with no rollback, so a 500 can leave part of the submission on disk. See [How saves are written](data-model.md#how-saves-are-written).

## Extending the server

- **New route:** add it in `Routes.setup_routes`, following the existing `try/except` and `handle_error` pattern, then add the caller to `apiServer.ts`.
- **Different storage:** implement `AbstractEventsAPI` and pass it in at `back-end/src/server/class_main.py:18`. Two cautions: the recommendation strategies call `load_event` directly and would still read the file system, and `get_event_data` is annotated as returning `EventWithWhiteTracks` in the interface while the routes need the dictionary that `EventApi` returns.
