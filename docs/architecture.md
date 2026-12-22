# Architecture

```mermaid
flowchart LR
  subgraph Browser
    UI[React pages and deck.gl map]
    LS[(localStorage<br/>unsaved work)]
    UI <--> LS
  end
  subgraph Flask server
    R[Routes]
    C[Event cache]
    S[Spline smoothing]
    E[Recommendation strategies]
    R --> C
    R --> S
    R --> E
    E --> C
  end
  F[(Event folders<br/>CSV and JSON)]
  UI -->|HTTPS, JSON| R
  C --> F
  R -->|save| F
  UI --> M[Mapbox base map]
```

There is no database and no authentication on the server. Event folders on disk are the only permanent store.

## Main parts

| Part | Location | Role |
|---|---|---|
| Front end | `front-end/my-app/src` | Login, event search and the map screen |
| Routes | `back-end/src/server` | HTTP API and error responses |
| Events | `back-end/src/events_logic` | Load, cache and save events |
| Recommendations | `back-end/src/recommendation` | Four interchangeable strategies |
| Smoothing | `back-end/src/utils/smooth_track` | Spline through the selected plots |
| Configuration | `back-end/config` | File names, event path, algorithm constants |
| Scripts | `back-end/scripts` | Scenario notebook and benchmarks |

## Main flows

### Open an event

1. The browser requests `GET /api/get-event/<event_id>`.
2. The server reads the event's CSV files, or uses its cache of up to 20 events, and joins `track_id` onto each plot. Plots without a track get `-1`.
3. All plots, saved tracks and plot-to-track links return in one JSON response.
4. The browser assigns colours, separates plots that already belong to a saved track, and shows plots up to the slider's current time, which starts at 0.

### Get recommendations

1. The user selects plots and chooses a strategy.
2. `POST /get-recommendation` sends the event ID, strategy name and selected plots.
3. The returned plots **replace** the current selection.

### Create and save a track

1. With at least four plots selected, `POST /creat-track` returns a smoothed line. Nothing is saved yet.
2. "Save" keeps the track in the browser, in `localStorage`.
3. Closing the event sends all unsaved tracks to `POST /submit-event`. The server appends them to the event's CSV files, writes notes, and drops the event from its cache.

Work stays on one browser until the event is closed.

## Things to know before changing code

- **A plot is identified by `plot_id` and `system_id` together.** `plot_id` alone is not unique; several places get this wrong (see [open problems](open-problems.md)).
- **`track_id` and white tracks are different things.** `track_id` comes with the recorded data. A white track is one a user built here.
- **The API path is `/creat-track`**, misspelled on both sides. Change both together.
- **Configuration loads once at startup.** `/config` re-reads the file on each call, so it can show values the server is not using.
- **Strategy names live in two places:** `RECOMMENDATIONS_NAMES` in the config and the map in `recomendations_manager.py`.
