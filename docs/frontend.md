# Front end

This document describes the React/TypeScript client in `front-end/my-app` as the code behaves today. Citations are repo-relative `path:line`. To keep them short, **`src/` below means `front-end/my-app/src/`**. Statements marked *(inference)* are conclusions drawn from the code or a library's documented behaviour, not something the code states.

Contents: [Stack](#1-stack-and-entry-point) · [Routing and pages](#2-routing-and-pages) · [User workflows](#3-user-workflows) · [Data flow and state](#4-data-flow-and-state) · [API client](#5-api-client) · [Hooks](#6-hook-reference) · [Components](#7-component-reference) · [Map rendering](#8-map-layers-and-rendering) · [Keyboard and mouse](#9-keyboard-and-mouse) · [Types](#10-types-and-constants) · [Styling](#11-styling) · [Tooling](#12-build-lint-and-type-checking)

## Vocabulary

| Term | Meaning in this code |
|---|---|
| Plot | One radar detection: position, time `t` (seconds), sensor (`system_id`), `STN`, `plot_id` (`src/type/types.ts:5`) |
| Sensor / system | The `system_id` of a plot |
| `track_id` | The track number the back end merged into the plot; `-1` means none |
| Past track | A white track already saved on the server for this event |
| UI track ("Today's list") | A track saved in the browser but not yet submitted (`UiTracks`) |
| View track | The spline most recently returned by "Create Track", not yet saved (`viewTrack`) |
| Associated plot | A plot whose `plot_id` appears in the server's white-track correlations |
| Halo | Plots highlighted by a double-click |

## 1. Stack and entry point

| Concern | Library | Where |
|---|---|---|
| UI | React 18, `StrictMode` | `src/main.tsx:10` |
| Build/dev server | Vite 5 with the SWC React plugin | `front-end/my-app/vite.config.js:5` |
| Routing | `react-router-dom` 6 | `src/pages/App.tsx:1` |
| Server state | `@tanstack/react-query` 5 | `src/pages/App.tsx:5` |
| 3D data layers | deck.gl 9 (`PointCloudLayer`, `LineLayer`) | `src/pages/Map.tsx:5` |
| Base map | Mapbox GL through `react-map-gl` 7 | `src/pages/Map.tsx:485` |
| Sliders | MUI `Slider` | `src/components/TimeSlider.tsx:2`, `src/components/createTrackSlider.tsx:2` |
| Dialogs | `react-modal` | `src/pages/Map.tsx:36` |
| HTTP | Browser `fetch` | `src/API/apiServer.ts:14` |

`package.json` lists more packages than the source uses; check for an import before assuming a dependency is in play. `@emotion/*` has no direct import but is MUI's styling engine *(inference)*.

Start-up path: `front-end/my-app/index.html` loads `/src/main.tsx`, which mounts `<App />` into `#root` and imports the global `index.css` (`src/main.tsx:4-17`). `App` creates one `QueryClient` with default options and wraps the router in its provider (`src/pages/App.tsx:6-21`).

### Environment variables

| Name | Read at | Effect |
|---|---|---|
| `VITE_MAPBOX_TOKEN` | `src/pages/Map.tsx:38` | Access token passed to the Mapbox base map |
| `VITE_PERF_MODE` | `src/utils/perfUtils.ts:9` | The exact string `true` enables timing markers and the FPS overlay |

Vite exposes these at build/dev-server start. The Vite config sets no `envDir`, so the file belongs in the project root, `front-end/my-app/.env` *(inference from Vite's default)*. `.env` is git-ignored (`.gitignore:16`).

The API address is not an environment variable; it is a constant in `src/API/apiServer.ts:6`.

## 2. Routing and pages

Routes are declared in `src/pages/App.tsx:14-18`. All pages are imported eagerly. There is no catch-all route, route guard, or error boundary.

| Path | Component | Purpose |
|---|---|---|
| `/` | `Login` | Client-side login form |
| `/event-page` | `EventsPage` | Search for and open an event |
| `/Map/:eventId` | `Map` | The working screen |

### Login (`src/pages/Login.tsx`)

- Holds `username`, `password` and `isPlaying`.
- `handleLogin` compares the input with a pair hard-coded in the component. On a match it writes `role` to `sessionStorage` and navigates to `/event-page`; otherwise it shows an `alert` (`src/pages/Login.tsx:55-63`).
- No request is sent, and nothing in the client reads `role` back. Opening `/event-page` or `/Map/<id>` directly works without logging in.
- It creates a looping `Audio` object. The first click anywhere on the page starts the music, a button toggles it, and leaving the page stops it (`src/pages/Login.tsx:14-53`).
- The inputs are not in a `<form>`, so Enter does not submit.

### EventsPage (`src/pages/EventsPage.tsx`)

- Loads event names with query key `['events']` (`src/pages/EventsPage.tsx:27-31`).
- Focuses the search box on mount. The result list is empty until the user types.
- Matching is a case-insensitive substring test that ignores whitespace (`src/pages/EventsPage.tsx:42-46`). Input is trimmed on every change.
- Clicking a result opens it. Hovering a result copies its name into the box without changing the filter. Enter always opens the **first** result (`src/pages/EventsPage.tsx:95-109`).
- Shows a full-page loader while loading. On failure it splits the `[Type] message` error text into two lines and offers Retry (`src/pages/EventsPage.tsx:64-76`).

### Map (`src/pages/Map.tsx`)

`Map` composes the hooks, owns the page state, and renders the map, controls, sidebar, sliders and modals. Early returns cover event loading, event failure and config failure (`src/pages/Map.tsx:338-371`). Both error screens' Retry button calls the *event* query's `refetch`.

On-screen regions:

| Region | Contents | Source |
|---|---|---|
| Left column, top | save the track, Close Event, Get Recommendation, clear, Choose recommendation type | `src/pages/Map.tsx:379-403` |
| Left column, lower | Reset look, Zoom In, Zoom Out | `src/pages/Map.tsx:374-378` |
| Right | Sidebar: colouring and track lists | `src/pages/Map.tsx:500` |
| Beside the sidebar | Create Track panel, only when at least 4 plots are selected | `src/pages/Map.tsx:453` |
| Bottom | Time slider | `src/pages/Map.tsx:502` |
| Over the map | Hover card and a dismissible "at least four plots" note | `src/pages/Map.tsx:490-497` |

## 3. User workflows

```mermaid
flowchart LR
  A[Log in] --> B[Find event]
  B --> C[Move time slider<br/>to reveal plots]
  C --> D[Select plots]
  D -->|optional| R[Get recommendation<br/>replaces selection]
  R --> E
  D --> E[Create Track<br/>server returns spline]
  E --> F[Save the track<br/>browser only]
  F --> D
  F -->|edit track| D
  F --> G[Close Event<br/>sends all UI tracks]
  G --> B
```

### Open an event and view plots

1. Log in, type part of an event name, then click a result or press Enter.
2. The map opens with the time slider at `0`. Only plots with `t <= time` are drawn, so the map looks empty until the slider moves past the first plot's time (`src/pages/Map.tsx:47`, `src/pages/Map.tsx:112-115`).
3. Plots already associated with a past track are hidden initially (`src/hooks/usePlots.ts:127-129`).

### Filter and colour

- **Time** is the only filter. It is cumulative: everything from the start up to the slider value.
- **Colour**: all plots are orange by default. The sidebar offers "By track id" and "By STN" (`src/components/Sidebar.tsx:43-45`). Colours are random and regenerated each time the event is processed (`src/utils/colors.ts:16`). There is no option to return to the default.
- **Highlight**: with a colour mode selected, double-click a plot to highlight its group. "By track id" replaces the highlight with all unassociated plots sharing the `track_id`; for `-1` it uses all plots without a track. "By STN" *adds* plots with the same `system_id` and `STN` (`src/pages/Map.tsx:135-152`). Highlighting does not select, and ignores the time slider.

### Select plots

Click a plot to add it to the selection; click again to remove it. A plot already in a past track or a UI track triggers an alert instead (`src/pages/Map.tsx:178-191`). "clear" empties the selection, the unsaved spline and the highlight (`src/pages/Map.tsx:248-252`).

### Get recommendations

1. Optionally open "Choose recommendation type". The list comes from `RECOMMENDATIONS_NAMES` in the server config. The choice lasts until the Map page unmounts.
2. Select at least one plot and press "Get Recommendation".
3. The response **replaces** the current selection, including when it is an empty list (`src/hooks/useTrackMutations.ts:67-71`).

The initial type is `dbscan` (`src/pages/Map.tsx:66`), although the dialog text says the default is by track id (`src/components/chooseRecommendationTypeModal.tsx:48`).

### Create, save, view and edit tracks

1. **Create**: with 4 or more plots selected, set the smoothing value (0 to 1, initially 0) and press "Create Track". The server returns spline points, stored as `viewTrack` and drawn as a line up to the current time.
2. **Save**: "save the track" is enabled while `viewTrack` is non-empty. The dialog offers an optional tag from `TAGS_FOR_WHITE_TRACK`. Saving stores the spline, the selection *at that moment*, and the tag in `UiTracks`; removes those plots from the map; and clears the selection (`src/pages/Map.tsx:211-245`). Nothing is sent to the server.
3. **View**: "show tracks list" in the sidebar lists past and UI tracks. "View Track" toggles a track's line and its plots.
4. **Edit**: "edit track" removes the UI track from the list and loads its plots and spline back into the working state, replacing whatever was there. The user must save again to keep it. The previous tag is not carried over (`src/hooks/useTracks.ts:108-122`). Past tracks cannot be edited.

### Close the event

1. "Close Event" is enabled once at least one UI track exists (`src/pages/Map.tsx:118-122`).
2. The dialog asks which **sensors were problematic**. These sensor numbers are the event "notes"; there is no free-text note.
3. Save posts all UI tracks and the sensor list. On success the client clears this event's local storage, invalidates the event query, returns to `/event-page` and shows an alert (`src/hooks/useTrackMutations.ts:47-57`). On failure it shows an alert and keeps local state.

The event stays in the event list and can be reopened; its new tracks then appear as past tracks.

## 4. Data flow and state

```mermaid
flowchart TD
  S[(Flask API)] -->|"eventData query"| Q[React Query cache]
  S -->|"config query"| Q
  Q --> P["usePlots: colours, association split"]
  P --> F[filteredPlots]
  F -->|"t <= time"| L[deck.gl layers]
  LS[(localStorage)] <--> U["selectedPlots, UiTracks,<br/>trackIndex, viewTrack"]
  U --> L
  U -->|create / recommend / close| M[useTrackMutations]
  M --> S
  M --> U
```

### React Query

| Key | Fetcher | `staleTime` | Used by |
|---|---|---|---|
| `['events']` | `fetchEvents` | 24 h | `src/pages/EventsPage.tsx:27` |
| `['eventData', eventId]` | `fetchEventPlots` | 24 h | `src/hooks/usePlots.ts:84` |
| `['config']` | `fetchConfig` | 24 h | `src/hooks/usePlots.ts:91` |

- Everything else uses library defaults: failed queries retry three times with back-off before an error screen appears, and unused data is dropped after five minutes *(inference from React Query 5 defaults)*. A 24-hour `staleTime` does not extend that second limit.
- The cache is in memory only. The persistence package is installed but not imported, so a page reload refetches.
- The only explicit invalidation is `['eventData', eventId]` after closing an event (`src/hooks/useTrackMutations.ts:53`).
- The three write operations are mutations. Only recommendations expose a pending flag to the UI.

### Browser storage

`usePersistentState` writes these `localStorage` keys on every change:

| Key | Content | Owner |
|---|---|---|
| `uiTracks-<eventId>` | Saved-but-unsubmitted tracks | `src/pages/Map.tsx:51` |
| `selectedPlots-<eventId>` | Full plot objects in the selection | `src/pages/Map.tsx:52` |
| `trackIndex-<eventId>` | Key for the next UI track | `src/pages/Map.tsx:54` |
| `viewTrack-<eventId>` | Unsaved spline | `src/hooks/useTracks.ts:21` |

Work in progress therefore survives a reload in the same browser, but is not shared between browsers or users. Slider time, colour mode, recommendation type, highlights and camera position are not persisted.

After a reload, `filteredPlots` is rebuilt from server data only, so plots belonging to restored UI tracks are visible again. Clicking them still triggers the "associated" alert, because that check consults `UiTracks`.

### Plot collections

| Name | Content |
|---|---|
| `plots` | All unassociated plots, with colours |
| `filteredPlots` | Working copy; changes as tracks are saved, viewed or edited |
| `filteredPlotsByTime` | `filteredPlots` up to the slider time (memo in `Map`) |
| `filteredSelectedPlots` | Selection up to the slider time |
| `plotsAssociateToTrack` | Plots belonging to past tracks |
| `plotsWithoutTrack_id` | Raw plots with `track_id === -1`, without colour or association fields |
| `plotsAroundToHalo` | Highlighted plots |

### Processing on load

`processPlotData` (`src/hooks/usePlots.ts:16-64`) assigns a random colour per `track_id` and per sensor/STN pair, marks `is_associate` by looking up `plot_id` in the correlations, and splits plots into associated and unassociated. An effect then copies the result into separate state variables and derives `maxTime`, `sensors` and `tracksIDs` (`src/hooks/usePlots.ts:116-136`).

## 5. API client

All calls are in `src/API/apiServer.ts` and target `https://127.0.0.1:5000`. No credentials or auth headers are sent. The server uses a local certificate, so the browser must trust it before calls succeed *(inference)*.

| Function | Request | Body | Returns | Server route |
|---|---|---|---|---|
| `fetchEvents` (`:13`) | `GET /api/events` | none | Trimmed event names | `back-end/src/server/routes.py:78` |
| `fetchEventPlots` (`:28`) | `GET /api/get-event/<id>` | none | `DictData` | `back-end/src/server/routes.py:107` |
| `submitPlots` (`:57`) | `POST /creat-track` | `data`, `smoothingFactor` | Spline points | `back-end/src/server/routes.py:142` |
| `getRecommendation` (`:76`) | `POST /get-recommendation` | `plots`, `eventId`, `recommendationType` | Plot records | `back-end/src/server/routes.py:204` |
| `sentEventTracks` (`:97`) | `POST /submit-event` | `event_id`, `tracks`, `notes` | Whole response body | `back-end/src/server/routes.py:171` |
| `fetchConfig` (`:115`) | `GET /config` | none | Server app config | `back-end/src/server/routes.py:63` |

`/creat-track` is spelled that way on both sides.

Successful responses use `{ success, data }`, except `/submit-event`, which returns `{ success, message }`. For a non-2xx response, `parseErrorFromResponse` builds an `Error` with the text `[type] message` from the server payload, or a fallback message (`src/utils/apiErrorHandler.ts:2`).

`DictData` keys are numeric: `1` plots, `2` white-track points, `3` correlations (`src/constants/eventDataKeys.ts`). They mirror the back-end enum `back-end/src/enums/event_data_keys.py`; change both together.

Contract details:

- `notes` is an array of sensor numbers here, while the route's docstring calls it a string (`back-end/src/server/routes.py:179`).
- Spline points from the server have no `id`; the client adds one on save (`src/pages/Map.tsx:213-216`).
- Recommended plots are raw server records, without the client-added `track_color`, `STN_color` and `is_associate`.

## 6. Hook reference

### `usePlots(eventId, selectedPlots)` (`src/hooks/usePlots.ts:66`)

Fetches the event and config, processes plots, and owns the plot collections. Returns:

- Data: `plots`, `existTracksPlots`, `tracksIDs`, `filteredPlots`, `filteredSelectedPlots`, `sensors`, `maxTime`, `plotsAroundToHalo`, `plotsAssociateToTrack`, `plotsWithoutTrack_id`, `connections`, `config`
- Setters: `setFilteredPlots`, `setFilteredPlotsByTime`, `setFilteredSelectedPlots`, `setPlotsAroundTohalo`
- Helper: `getFillColor(plot, paintState)`, where `1` is track colour, `2` is STN colour, anything else is orange
- Status: `isLoading`, `isError`, `refetch` (event query) and `isErrorConfig`

`setFilteredPlotsByTime` writes a state value that is not returned; the rendered list is the memo in `Map`.

### `useTracks(...)` (`src/hooks/useTracks.ts:5`)

Positional arguments, in order: `eventId, existTracksPlots, UiTracks, time, connections, plots, plotsAssociateToTrack, setTrackIndex, setUiTracks, setSelectedPlots, setFilteredPlots`.

Owns `tracksToSee` (points of every displayed track), the persisted `viewTrack`, and a time-filtered copy of each. Returns those with their setters, plus:

- `handleSeeTrack(id)`: toggle a past track. Adding also adds its plots, matched on `plot_id` and `system_id`.
- `handleSeeUiTrack(id)`: toggle a UI track.
- `editUiTrack(id)`: move a UI track back to the working state and decrement `trackIndex`.
- `updateFilteredPlotsForUiTracks`: internal helper that is also returned.

Whether a track is displayed is determined by its numeric `id` within `tracksToSee`. Past and UI tracks share that number space.

### `useTrackMutations({...})` (`src/hooks/useTrackMutations.ts:18`)

Arguments: `setViewTrack`, `setUiTracks`, `setSelectedPlots`, `UiTracks`, `eventNotes`, `eventId`, `recommendationType`.

| Returned | On success | On error |
|---|---|---|
| `createTrack({ selectedPlots, smoothingFactor })` | Sets `viewTrack` | Alert |
| `getRecommendation({ selectedPlots, eventId, recommendationType })` | Replaces the selection | Alert |
| `closeEvent()` | Clears state and storage, invalidates, navigates, alerts | Alert |
| `isGettingRecommendation` | Pending flag | |

`closeEvent` takes no arguments; it reads `UiTracks` and `eventNotes` from the hook's closure. `Map` calls `setEventNotes(notes)` immediately before it (`src/pages/Map.tsx:100-103`). This delivers the new notes only because React re-renders, and React Query refreshes the pending mutation's options, before the mutation function runs *(inference from the locked versions' source; not executed)*. Passing the notes as a mutation variable would remove that timing dependency.

### `useMapViewState()` (`src/hooks/useMapViewState.ts:15`)

Owns the camera: `viewState` and `keyPressed`. Returns both, along with `setViewState`, `increasePitch`, `decreasePitch`, `increaseBearing`, `decreaseBearing`, `resetLook`, `zoomIn`, `zoomOut` and `handleViewStateChange`. Registers a `keydown` listener on `window` while mounted. Zoom buttons move by 0.2.

### `useSplineSegments(tracksToSeeByTime, viewTrackByTime)` (`src/hooks/useSplineSegments.ts:5`)

Converts track points into source/target line segments. Displayed tracks are grouped by `id`; the unsaved view track is handled separately. Returns `{ combinedSplineData }`.

### `usePersistentState(key, defaultValue)` (`src/hooks/usePersistentState.ts:3`)

`useState` backed by `localStorage`. It reads once on mount and writes on each change; it does not re-read if `key` changes. Storage errors are logged, not shown. `clearPersistentState(keys)` removes entries.

### `useDoubleClick(...)` (`src/hooks/useDoubleClick.ts:11`)

Generic single/double-click discriminator. Not used; `Map` has its own implementation.

## 7. Component reference

All are in `src/components/`. "State" is local component state.

| Component | Props | State | Behaviour |
|---|---|---|---|
| `Button` | `label`, `onClick`, `type`, `className`, `disabled`, `style`, `tooltip` | none | Styled button with `aria-label`. `Map` does not pass `tooltip` through |
| `CloseEventNotesModal` | `isOpen`, `onClose`, `onSubmit(number[])`, `sensors` | Checked sensors | Submits the sensors, then closes |
| `saveTrackModal` | `isOpen`, `onClose`, `onSubmit(string)`, `config` | Chosen tag, options | Submits the tag, or an empty string, then closes |
| `chooseRecommendationTypeModal` | `isOpen`, `onClose`, `onSubmit(string)`, `config` | Chosen type, options | Save is disabled until a type is chosen |
| `createTrackSlider` | `isOpen` (unused), `onSubmit(number)` | Smoothing value | Slider and number input, 0 to 1 in steps of 0.01 |
| `TimeSlider` | `time`, `maxTime`, `onTimeChange` | none | Range 0 to `maxTime` in steps of 0.1 |
| `Sidebar` | `tracksIDs`, `UiTracks`, `paintState`, `setPaintState`, `handleSeeTrack`, `handleSeeUiTrack`, `editUiTrack`, `sensors` (unused) | List visibility | Colour selector and track lists |
| `HoverInfo` | `hoverInfo` or `null` | none | Card beside the pointer: position, time, `target_id`, association |
| `FPSCounter` | none | Current, average, minimum FPS | Renders only in perf mode; samples every 500 ms |

The modals stay mounted while closed, so their last choice is still selected when reopened.

### Utilities

- `src/utils/colors.ts`: `getColor()` returns a random bright RGB triple.
- `src/utils/apiErrorHandler.ts`: see [API client](#5-api-client).
- `src/utils/perfUtils.ts`: `markPerf`, `getMetrics`, `resetMetrics`, `printSummary`, `exportMetricsCSV`. In perf mode these are also available as `window.__PERF_UTILS`. Metrics are reset at each event fetch (`src/API/apiServer.ts:30`).

## 8. Map layers and rendering

Layers are passed in this order, so later ones draw on top (`src/pages/Map.tsx:472`):

| Layer id | Type | Data | Appearance | Pickable |
|---|---|---|---|---|
| `point-cloud-layer` | `PointCloudLayer` | `filteredPlotsByTime` | Size 2, colour from `getFillColor` | Yes |
| `spline-line-layer` | `LineLayer` | `combinedSplineData` | Blue | No |
| `selected-layer` | `PointCloudLayer` | Time-filtered selection plus highlighted plots | Size 5, translucent yellow | Yes |

- Positions are `[longitude, latitude, altitude]`.
- Each layer is memoised separately. The point layers copy their data array whenever their memo runs, so moving the slider rebuilds the visible point data.
- The memo dependency lists determine which values the click handlers see (`src/pages/Map.tsx:288`, `src/pages/Map.tsx:320`). If a click handler starts using new state, review those lists.
- `viewState` is passed as deck.gl's `initialViewState`, and `onViewStateChange` copies camera changes back into React state (`src/pages/Map.tsx:463-475`). deck.gl adopts a new `initialViewState` whenever it differs from the last one, which is how the zoom, reset and arrow-key controls take effect *(inference from deck.gl 9.0.29 source)*.
- The base map is the Mapbox `dark-v10` style and needs network access to Mapbox.
- Each hover event updates `hoverInfo` in `Map`, so the page component re-renders as the pointer moves over plots.
- In perf mode, `onAfterRender` records the first frame that contains at least one visible plot (`src/pages/Map.tsx:476-483`). Since time starts at 0, that frame normally occurs only after the user moves the slider.

## 9. Keyboard and mouse

| Input | Where | Effect | Source |
|---|---|---|---|
| Up / Down arrow | Map page | Pitch −10° / +5° (0 to 85) | `src/hooks/useMapViewState.ts:20-36` |
| Left / Right arrow | Map page | Bearing +10° / −10° | `src/hooks/useMapViewState.ts:38-54` |
| Enter | Event search | Open the first result | `src/pages/EventsPage.tsx:96` |
| Click a plot | Map | Select or deselect after a 300 ms delay | `src/pages/Map.tsx:164-193` |
| Second click within 300 ms | Map | Highlight the group; needs a colour mode | `src/pages/Map.tsx:156-161` |
| Hover a plot | Map | Show the hover card | `src/pages/Map.tsx:268` |
| Drag, wheel | Map | Pan, smooth zoom | `src/pages/Map.tsx:465-466` |
| Rotate drag | Map | Rotate and tilt | `src/pages/Map.tsx:467` |

Arrow keys are handled at `window` level regardless of focus, so they also move the camera while a slider or input is focused. deck.gl's own keyboard control and double-click zoom are disabled. The double-click check is time-based only: it does not verify that both clicks hit the same plot.

## 10. Types and constants

- `src/type/types.ts` holds the shared types: `Plot`, `TrackPlot`, `TrackData`, `DictData`, `Segment`, `CustomViewState`, `UsePlotsResult` and others.
- `Plot` describes the *processed* plot. Raw server records lack `track_color`, `STN_color` and `is_associate`, although the same type is used for them.
- `submitPlots`, `getRecommendation` and `fetchConfig` return `any`, so response shapes are not checked at compile time.
- `src/type/types.d.ts` shares a base name with `types.ts`. TypeScript prefers the `.ts` file, so do not rely on declarations in the `.d.ts` file *(inference)*.
- `src/declarations.d.ts` declares `.mp3` imports.

## 11. Styling

Styling is plain global CSS; there are no CSS modules. Because all pages are imported at start-up, every imported stylesheet can affect every page.

| File under `src/styles/` | Covers | Imported by |
|---|---|---|
| `index.css` | Reset, root and button defaults | `src/main.tsx` |
| `base.css`, `layout.css`, `utilities.css` | Page basics, map and sidebar layout, helper classes | `src/pages/App.tsx`, `src/pages/Map.tsx` |
| `logIn.css` | Login page, and the global `body` | `src/pages/Login.tsx` |
| `eventsPage.css` | Event search | `src/pages/EventsPage.tsx` |
| `errorsAndLoader.css` | Loader and error screens | `EventsPage`, `Map` |
| `slider.css` | Time slider | `TimeSlider` |
| `componentsStyles/buttons.css` | Buttons, tooltip, bottom controls | `Button` |
| `componentsStyles/map.css` | Map overlays and control positions | `Map` |
| `componentsStyles/modal.css` | Dialogs and smoothing input | The three modals, `createTrackSlider` |
| `componentsStyles/sidebar.css` | Sidebar, and **global** `ul`/`li` rules | `Sidebar` |
| `allStyles.css`, `App.css`, `componentsStyles/controlers.css`, `componentsStyles/trackSlider.css` | Not imported; the last is empty | none |

Before editing a rule, search for the selector: several (`.sidebar-container`, `.slider-container`, `.time-label`, the modal button classes) are defined more than once, sometimes within one file. `FPSCounter` uses inline styles.

Images referenced from CSS: `alon_rocket.jpg` (events page), `error_load_events.png` (events error) and `src/assets/image.png` (map error).

## 12. Build, lint and type checking

Scripts in `front-end/my-app/package.json`: `dev`, `build`, `lint`, `preview`.

- `build` runs `vite build`, which transpiles without type checking. `tsconfig.json` is `strict` and `noEmit`, but no script runs `tsc`.
- The ESLint config matches only `**/*.{js,jsx}` (`front-end/my-app/eslint.config.js:10`), so the TypeScript source is not linted.
- There is no test script and there are no front-end test files.
- `front-end/my-app/README.md` is the unmodified Vite template.
