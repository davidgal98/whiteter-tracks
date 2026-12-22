# Performance testing

What the performance tooling does today and how far to trust its numbers. The longer originals are `performance_testing_guide.md` (how-to), `performance_testing_plan.md` (goals and later phases) and `implementation_plan.md` (phase 1 design), all in the repository root.

**No measured baseline is committed.** The timing tables in `performance_testing_guide.md` are illustrations, not results.

## Goals

From `performance_testing_plan.md`:

- Load time grows at most linearly with the number of plots.
- The map holds 60 FPS while panning, zooming and rotating.
- Recommendation time is measured per strategy, so optimisations can be compared.

## Tools

### Dataset generator

```bash
cd back-end
python scripts/generate_benchmark_datasets.py
```

Creates `benchmark_10k`, `_50k`, `_100k`, `_250k` and `_500k` under `back-end/resource/events/`, then checks row counts. The random seed is fixed, so output is repeatable (`back-end/scripts/generate_benchmark_datasets.py:69`). The folders are not git-ignored; take care not to commit them.

The points are uniform noise: position, sensor, STN and target are drawn independently, with one plot every 1.5 s (`:72-95`). There are no real tracks in the data. It is useful for volume, but not for judging recommendation quality or typical clustering time.

### Recommendation benchmark

```bash
cd back-end/src
python ../scripts/benchmark_recommendations.py
```

Runs `stn`, `trackid`, `dbscan` and `motion_vector` three times on each dataset and writes `back-end/benchmark_results/recommendation_benchmarks.csv`.

- `EVENTS_FOLDER` must point at this repository's events. The script checks the repository folder but loads through the app config (`back-end/scripts/benchmark_recommendations.py:35`, `:146`).
- **Every `dbscan` run currently fails** because of a bug in that strategy ([H1](open-problems.md#h1-the-default-recommendation-always-fails)).
- **`motion_vector` is impractical on the larger datasets.** It took 30 s on 4,000 plots and its cost grows roughly with the square of the size ([H8](open-problems.md#h8-motion_vector-is-too-slow-for-large-events)). Shorten the `BENCHMARK_EVENTS` and `STRATEGIES` lists before a first run.
- The five seed plots are always the same block, one third of the way through the event, not random (`:77-79`).
- The event stays cached between runs, so compare run 1 with runs 2 and 3 in the CSV before relying on the average.

### Back-end timing headers

`GET /api/get-event/<event_id>` returns `X-Backend-Load-Time-Ms` and `X-Backend-Serialize-Time-Ms` (`back-end/src/server/routes.py`). A repeat request can be served from the event cache, so restart the server for a cold measurement.

### Front-end markers and FPS overlay

Set `VITE_PERF_MODE=true` in `front-end/my-app/.env` and restart Vite. Loading an event then logs markers and prints a summary; an FPS overlay appears on the map.

| Marker | Moment | Set in |
|---|---|---|
| `T1_FETCH_START` | Before `fetch` | `src/API/apiServer.ts` |
| `T2_RESPONSE_RECEIVED` | Response headers arrived | `src/API/apiServer.ts` |
| `T3_JSON_PARSED` | Body downloaded and parsed | `src/API/apiServer.ts` |
| `T4_PROCESSING_START`, `T5_PROCESSING_COMPLETE` | Around `processPlotData` | `src/hooks/usePlots.ts` |
| `T6_RENDER_START`, `T7_LAYERS_CONSTRUCTED` | Around layer creation | `src/pages/Map.tsx` |
| `T_END_FIRST_RENDER` | First deck.gl render with plots | `src/pages/Map.tsx` |

In the browser console, `window.__PERF_UTILS` offers `printSummary()`, `exportMetricsCSV()`, `getMetrics()` and `resetMetrics()`.

## Reading the numbers correctly

- **"First Render" and "TOTAL" do not cover rendering the dataset.** The map opens with the time slider at 0, and a benchmark dataset has one plot at time 0. The marker fires for that single plot; the rest appear only when the slider moves. For the sample events, which start at time 5, the marker waits until someone moves the slider.
- **"Network (fetch)", T1 to T2, is mostly waiting for the server.** It includes back-end load and serialisation. Subtract the two `X-Backend-*` values to estimate the rest.
- **"JSON Parse", T2 to T3, includes downloading the body**, because `fetch` resolves when the headers arrive. The guide describes these two the other way round.
- **An event already in the React Query cache is not fetched again**, so T1 to T3 are missing or left over from an earlier load. Reload the page between measurements.
- **The FPS minimum covers the whole time the map is open**, including the stall while data loads (`front-end/my-app/src/components/FPSCounter.tsx:41`). It is not the minimum while panning.
- **The exported CSV breaks on metadata.** JSON metadata containing commas is written unquoted (`front-end/my-app/src/utils/perfUtils.ts:136-140`), so those rows get extra columns.

## Planned but not built

From `performance_testing_plan.md`; nothing in the repository implements these yet:

- Phase 2 datasets that mix real tracks with background noise.
- One script that runs the whole benchmark.
- Side-by-side comparison of versions (v1, v1.1 and so on).
- An interactive results dashboard.
- Automated camera movement for repeatable FPS measurements.
