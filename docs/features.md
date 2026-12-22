# Features

What the app does today. **Works** means no serious problem was found while reading the code, not that it was tested in a browser. IDs such as H1 point to [open problems](open-problems.md).

## Events

| Feature | State | Source |
|---|---|---|
| List and search events | Works, once the event path is configured (H6) | `front-end/my-app/src/pages/EventsPage.tsx:33` |
| Load plots, saved tracks and links | Partial: track IDs missing in 5 of 7 sample events (H5) | `back-end/src/events_logic/event_cache.py:33` |
| Cache recent events on the server | Works | `back-end/src/events_logic/event_cache.py:14` |
| Close an event and save its tracks | Partial: can link the wrong sensor (H2) | `back-end/src/events_logic/events_api.py:53` |
| Record problem sensors when closing | Works; nothing in the app shows them later | `front-end/my-app/src/components/CloseEventNotesModal.tsx:12` |

## Map

| Feature | State | Source |
|---|---|---|
| 3D plots on a Mapbox base map | Works; needs a token | `front-end/my-app/src/pages/Map.tsx:462` |
| Time slider, showing plots up to a time | Works; map looks empty at first (M14) | `front-end/my-app/src/components/TimeSlider.tsx:11` |
| Colour by track ID or STN | Works; track colours need H5 fixed | `front-end/my-app/src/components/Sidebar.tsx:38` |
| Click to select plots | Works; confuses plots that share an ID (H2) | `front-end/my-app/src/pages/Map.tsx:153` |
| Double-click to highlight a track or STN group | Partial (M16) | `front-end/my-app/src/pages/Map.tsx:135` |
| Hover details | Works | `front-end/my-app/src/components/HoverInfo.tsx:16` |
| Camera by keyboard and buttons | Works; also reacts while using form controls | `front-end/my-app/src/hooks/useMapViewState.ts:15` |

## Tracks

| Feature | State | Source |
|---|---|---|
| Create a smoothed track from 4 or more plots | Works; drops plots with equal times (M8) | `back-end/src/utils/smooth_track/spline_processing.py:8` |
| Save a track in the browser with an optional tag | Partial: line and plots can disagree (H4) | `front-end/my-app/src/pages/Map.tsx:211` |
| Edit an unsubmitted track | Unsafe: can destroy another track (H3) | `front-end/my-app/src/hooks/useTracks.ts:108` |
| Show or hide saved and unsubmitted tracks | Partial: IDs collide (M12) | `front-end/my-app/src/hooks/useTracks.ts:78` |
| Keep unsaved work across a reload | Works; storage-full errors are only logged | `front-end/my-app/src/hooks/usePersistentState.ts:3` |

## Recommendations

| Strategy | What it suggests | State | Source |
|---|---|---|---|
| `dbscan` (default) | Plots close in space and time, grown outward from the selection | **Broken** (H1) | `back-end/src/recommendation/implementations/dbscan.py:20` |
| `motion_vector` | Clusters lying ahead along the selection's direction | Unreliable and slow (H7, H8) | `back-end/src/recommendation/implementations/motion_vector_recommendation/recommendation.py:30` |
| `trackid` | Plots with the same `track_id` | Partial: may return the whole event (H5) | `back-end/src/recommendation/implementations/recomendation_by_track_id.py:6` |
| `stn` | Plots with the same sensor and STN | Works | `back-end/src/recommendation/implementations/recomendation_by_stn.py:6` |

## Access

| Feature | State | Source |
|---|---|---|
| Login page | Not real protection (H9) | `front-end/my-app/src/pages/Login.tsx:55` |
| HTTPS | Works, with a compromised key (H10) | `back-end/src/server/class_main.py:22` |

## Developer tools

| Feature | State | Source |
|---|---|---|
| Status page, `/health` and `/config` | Works | `back-end/src/server/routes.py:27` |
| Scenario notebook | Needs its output renamed; geometry errors (M18) | `back-end/scripts/events_senario_generation/scenario_generation.ipynb` |
| Benchmark datasets of 10k to 500k plots | Works; data is random noise | `back-end/scripts/generate_benchmark_datasets.py` |
| Recommendation benchmark | Runs, but every `dbscan` row fails (H1) | `back-end/scripts/benchmark_recommendations.py` |
| Load-time markers and FPS overlay | Partial: does not measure a full render (M17) | `front-end/my-app/src/utils/perfUtils.ts:9` |

## Not present

Automated tests, CI, real user accounts, deployment configuration, a way to delete or edit submitted tracks, and any screen that shows saved notes.
