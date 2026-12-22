# Recommendation engine

Given plots the user has selected in an event, the recommendation engine returns other plots of that event that may belong to the same track. This page describes what the code does at commit `7230ff6`, including where it differs from its own docstrings and comments.

Related pages: [backend.md](backend.md), [data-model.md](data-model.md), [frontend.md](frontend.md).

Statements marked **Inference** are interpretation. Statements marked **Observed** come from running the engine read-only against the sample events, with pandas 3.0.2, numpy 2.4.3, scipy 1.17.1, scikit-learn 1.8.0 and a minimal stand-in for `cachetools.LRUCache`. These are not the library versions listed in `requirements_formatted.txt`.

## Contents

1. [At a glance](#1-at-a-glance)
2. [Request flow and dispatch](#2-request-flow-and-dispatch)
3. [Input columns and units](#3-input-columns-and-units)
4. [Distance metrics](#4-distance-metrics)
5. [Local velocity and local eps](#5-local-velocity-and-local-eps)
6. [KD-tree building and filtering](#6-kd-tree-building-and-filtering)
7. [Custom adaptive DBSCAN](#7-custom-adaptive-dbscan)
8. [Strategy: `stn`](#8-strategy-stn)
9. [Strategy: `trackid`](#9-strategy-trackid)
10. [Strategy: `dbscan`](#10-strategy-dbscan)
11. [Strategy: `motion_vector`](#11-strategy-motion_vector)
12. [Caches](#12-caches)
13. [Constants](#13-constants)
14. [Adding a strategy](#14-adding-a-strategy)

## 1. At a glance

| Name | Class | Idea | Extra output fields |
|---|---|---|---|
| `stn` | `STNRecommendation` | All plots sharing a selected `(system_id, STN)` pair | none |
| `trackid` | `TrackIDRecommendation` | All plots sharing a selected plot's `track_id` | none |
| `dbscan` | `DBSCANRecommendation` | Grow outward from each selected plot, using a locally estimated radius | `cluster`, `v_avg`, `eps` |
| `motion_vector` | `MotionVectorRecommendation` | Cluster the whole event, then chain later clusters onto the selection by extrapolating its motion | `cluster`, `v_avg`, `eps` |

**`dbscan` does not currently complete.** It calls `self.find_plot_index`, which the class does not define (`back-end/src/recommendation/implementations/dbscan.py:66`); the function of that name is imported at module level (`back-end/src/recommendation/implementations/dbscan.py:6`). Any request that reaches that line raises `AttributeError`, returned as HTTP 500. `dbscan` is also the front end's initial strategy (`front-end/my-app/src/pages/Map.tsx:66`). Section 10 describes the algorithm as written, including the part that is not reached.

## 2. Request flow and dispatch

### The abstraction

`AbstractRecommendationStrategy` has one abstract method, `recommend(event_id: str, selected_plots: List[dict]) -> List[dict]` (`back-end/src/recommendation/abstract_recommendation_strategy.py:4-23`). Strategies receive an event ID, not a DataFrame, and each loads the event itself through `load_event`.

### The manager

`RECOMMENDATION_MAP` maps a lower-case name to a class (`back-end/src/recommendation/recomendations_manager.py:7-12`). `get_recommendation_base_on_strategy` lower-cases the name, looks it up, creates a new instance and calls `recommend` (`back-end/src/recommendation/recomendations_manager.py:14-22`). An unknown name raises `ValueError`. Instances hold no state between requests; everything shared lives in the module-level caches ([section 12](#12-caches)).

### The call site

The only application call site is `POST /get-recommendation` (`back-end/src/server/routes.py:204-235`). `back-end/scripts/benchmark_recommendations.py:104` also calls the manager.

```mermaid
sequenceDiagram
    participant UI as Front end
    participant R as routes.py
    participant M as recomendations_manager
    participant S as Strategy
    participant E as event_cache
    UI->>R: POST plots, eventId, recommendationType
    R->>M: get_recommendation_base_on_strategy
    M->>S: new instance, recommend(event_id, selected_plots)
    S->>E: load_event(event_id)
    E-->>S: event with df_plots
    S-->>UI: success, data: list of plot records
```

| Request field | Default | Meaning |
|---|---|---|
| `plots` | `[]` | Selected plot records |
| `eventId` | `''` | Event folder name |
| `recommendationType` | `''` | Key in `RECOMMENDATION_MAP`, case-insensitive |

Success returns `{"success": true, "data": [...]}`. A `ValueError` becomes HTTP 400 and any other exception HTTP 500 (`back-end/src/server/routes.py:232-235`). An empty `plots` list with a non-empty type is rejected with "No data received" (`back-end/src/server/routes.py:226-227`), so the strategies' own empty-selection behaviour only matters to direct callers.

The front end replaces its current selection with the returned list (`front-end/my-app/src/hooks/useTrackMutations.ts:67-71`). A strategy that omits the selected plots therefore deselects them.

The names shown in the UI come from a separate list, `RECOMMENDATIONS_NAMES` (`back-end/config/app_config.yaml:1`), read by `front-end/my-app/src/components/chooseRecommendationTypeModal.tsx:20-24`. Nothing checks that it matches `RECOMMENDATION_MAP`.

## 3. Input columns and units

`event.df_plots` is `plots.csv` left-joined with the plot correlations on `(plot_id, system_id)` to add `track_id`. Plots without a match get `-1`. If the correlations file is missing, empty or lacks the needed columns, every plot gets `-1` (`back-end/src/events_logic/event_cache.py:47-57`).

| Column | Used by | Meaning and unit |
|---|---|---|
| `plot_id`, `system_id` | all | Together they identify a plot. `system_id` is the sensor ID in the scenario notebook. |
| `x`, `y`, `z` | `dbscan`, `motion_vector` | Cartesian position. Metres according to `back-end/src/recommendation/utils/math/distance_metrics.py:94`. **Inference:** ECEF, since the scenario notebook generates ECEF and the sample values have Earth-radius magnitude. |
| `t` | `dbscan`, `motion_vector` | Seconds according to `back-end/src/recommendation/utils/math/distance_metrics.py:95`. The sample events start at 5.0. |
| `STN` | `stn` | Not defined in the engine. `back-end/scripts/generate_benchmark_datasets.py:90` calls it a sensor tracking number. |
| `track_id` | `trackid` | Existing track assignment, `-1` for none |

The engine does not use `sig_x`, `sig_y`, `sig_z`, `target_id`, `latitude`, `longitude` or `altitude`; it passes them through to the output.

Strategies identify selected plots by `(plot_id, system_id)`, but `motion_vector` and `dbscan` also read coordinates from the submitted records. IDs must be numeric: string IDs make `trackid` and `motion_vector` raise `ValueError` (**Observed**).

The `Plot` dataclass (`back-end/src/custom_types/plot_type.py:4-19`) is not used by the engine, which works on dictionaries and DataFrames. It does use `EventWithWhiteTracks` as a type annotation, and `TimedPoint` (`back-end/src/custom_types/time_point.py:5-10`) for centres of mass.

## 4. Distance metrics

All space-time distances convert a time difference to a length with a velocity `v` and a dimensionless weight `λ`.

### Space-time distance

`minkowski_distance_plus_time` (`back-end/src/recommendation/utils/math/distance_metrics.py:13-36`), with exponent 2:

```text
d(p, q) = sqrt( Δx² + Δy² + Δz² + (|Δt| · v_avg · λ_t)² )
```

`compute_distances_to_center` (`back-end/src/recommendation/utils/math/distance_metrics.py:38-79`) is the vectorised form, from one centre plot to every row. It raises `ValueError` if the centre is absent. It uses the centre's index label as an array position (`back-end/src/recommendation/utils/math/distance_metrics.py:68-76`), so it needs a DataFrame with a default 0..N-1 index; its only caller builds one.

`calc_distance_between_two_center_mass` (`back-end/src/recommendation/implementations/motion_vector_recommendation/vector_utils.py:111-132`) applies the same formula to two `TimedPoint` objects.

### Which λ applies where

| Step | λ | Source |
|---|---|---|
| Counting neighbours for `eps` | 0.8 | `DEFAULT_LAMBDA_T`, `back-end/src/recommendation/utils/processing/parameter_estimation_utils.py:57` |
| `dbscan` expansion | 1.0 | `DEFAULT_TIME_WEIGHT`, stored in a variable named `DEFAULT_LAMBDA_T`, `back-end/src/recommendation/implementations/dbscan.py:17` |
| Splitting the selection | 0.8 | `DEFAULT_LAMBDA_T`, `back-end/src/recommendation/implementations/motion_vector_recommendation/clustering.py:18` |
| Expanding a user cluster | 1.0 | Literal, `back-end/src/recommendation/implementations/motion_vector_recommendation/clustering.py:140` |
| Custom adaptive DBSCAN | 0.8 | `DEFAULT_LAMBDA_T`, `back-end/src/recommendation/utils/clustering/custom_adaptive_dbscan.py:23` |
| Jump check when matching | 1.0 | `MATCHING_LAMBDA_T`, `back-end/src/recommendation/implementations/motion_vector_recommendation/recommendation.py:263` |
| Prediction error when matching | 0.3, no effect | `CENTER_MATCH_LAMBDA_T`, `back-end/src/recommendation/implementations/motion_vector_recommendation/recommendation.py:273` |

### Velocity from density

`estimate_velocity_from_density` (`back-end/src/recommendation/utils/math/distance_metrics.py:131-158`):

```text
v = max_velocity / (1 + α · n)        n = number of neighbours, α = 0.4
v = max_velocity                      if n = 0
```

This is a density heuristic, not a measured speed: more neighbours give a lower value, whatever the plots' real motion.

`calculate_average_velocity` (`back-end/src/recommendation/utils/math/distance_metrics.py:81-129`) does compute a real path speed (total distance over total elapsed time), but nothing calls it.

## 5. Local velocity and local eps

`dbscan` and `motion_vector` both compute these per plot. `dbscan` does so over its filtered subset and `motion_vector` over the whole event, so the same plot can get different values.

### `v_avg`

`compute_list_v_avg` (`back-end/src/recommendation/utils/compute_parameters_for_groups/compute_local_v_avg.py:13-54`), for each plot:

1. Count plots within 5000 of it in `x, y, z`. Time is ignored, and the plot counts itself.
2. Apply the density formula with `max_velocity = 1000`.

Because each plot counts itself, `n` is at least 1 and the result is at most `1000 / 1.4 ≈ 714.3`. The 5000 and 1000 are literal defaults (`back-end/src/recommendation/utils/compute_parameters_for_groups/compute_local_v_avg.py:16-17`), not read from the similarly valued `ADAPTIVE_RADIUS` and `MAX_POSSIBLE_VELOCITY`.

### `eps`

`compute_list_eps` calls `estimate_adaptive_clustering_radius` for each plot (`back-end/src/recommendation/utils/compute_parameters_for_groups/compute_local_eps.py:37-40`, `back-end/src/recommendation/utils/processing/parameter_estimation_utils.py:50-88`):

1. Compute the space-time distance to every plot, using this plot's `v_avg` and λ = 0.8.
2. Count the others within `ADAPTIVE_RADIUS` (5000), excluding the plot itself.
3. Return:

```text
eps = 3000                               if count = 0
eps = 3000 / (1 + sqrt(count)) · 3.5     otherwise
```

| Neighbours | 0 | 1 | 5 | 6 | 7 | 10 | 50 | 100 |
|---|---|---|---|---|---|---|---|---|
| `eps` | 3000 | 5250 | 3244.7 | 3043.9 | 2880.1 | 2522.7 | 1300.9 | 954.5 |

`MAX_CLUSTERING_EPSILON` is therefore not a true cap: the scale factor is applied after it, so 1 to 6 neighbours give more than 3000, and an isolated plot gets a smaller radius than one with a single neighbour. There is no lower bound; `MIN_CLUSTERING_EPSILON` is not used here.

Each call builds a DataFrame from all plots (`back-end/src/recommendation/utils/processing/parameter_estimation_utils.py:75`), so total cost grows quadratically. **Observed**, uncached, on uniformly random plots:

| Plots | `v_avg` | `eps` |
|---|---|---|
| 1000 | 0.06 s | 3.5 s |
| 2000 | 0.19 s | 9.5 s |
| 4000 | 0.64 s | 29.9 s |

`estimate_clustering_radius` (`back-end/src/recommendation/utils/processing/parameter_estimation_utils.py:22-48`), a purely spatial k-nearest-neighbour alternative, has no callers.

## 6. KD-tree building and filtering

`build_kdtree_with_cache` (`back-end/src/recommendation/utils/tree_cache/build_tree_cache.py:30-62`) builds a SciPy `KDTree` over `[x, y, z, t · time_weight]`. It returns the tree and a list of `(plot_id, system_id)` keys in row order.

`filter_relevant_plots` (`back-end/src/recommendation/utils/tree_cache/build_tree_cache.py:65-108`) queries a ball of radius `DEFAULT_FILTER_RADIUS` (15000) around each selected plot's submitted coordinates and returns the union, in original row order. It raises `ValueError` if the selection is empty.

With `time_weight = 1.0`, one second counts the same as one metre, so the filter is almost entirely spatial for events lasting a few minutes. Unlike the metrics in section 4, it does not multiply time by a velocity.

## 7. Custom adaptive DBSCAN

`custom_adaptive_dbscan` (`back-end/src/recommendation/utils/clustering/custom_adaptive_dbscan.py:17-92`) is used only by `motion_vector`. It takes a DataFrame, the same rows as dictionaries, and per-row `v_avg` and `eps`, and returns one integer label per row.

1. Get a KD-tree for the DataFrame.
2. For each unvisited row, in order, start a new cluster.
3. Fetch candidates in a ball of radius `MAX_KDTREE_RADIUS` (15000), and keep those whose space-time distance is at most this row's `eps`, using this row's `v_avg`.
4. Queue all of those neighbours.
5. For each queued row not yet visited, find its neighbours using its own `eps` and `v_avg`. Queue them only if there are at least `DBSCAN_MIN_SAMPLES` (5), not counting the row itself.
6. Label each dequeued row, unless an earlier cluster already has it.

It differs from standard DBSCAN:

- **There is no noise.** Every starting row gets a cluster even with no neighbours (`back-end/src/recommendation/utils/clustering/custom_adaptive_dbscan.py:67`). **Observed:** four isolated points returned labels `[0, 1, 2, 3]`.
- **The starting row need not be a core point.** `min_samples` only limits further expansion.
- **Neighbourhoods are asymmetric.** A can reach B while B cannot reach A, because each uses its own `eps` and `v_avg`. Results can depend on row order.

The docstring says the tree uses `t * lambda_t`; the code uses `DEFAULT_TIME_WEIGHT` (`back-end/src/recommendation/utils/clustering/custom_adaptive_dbscan.py:49`). Query points use unweighted `t` (`back-end/src/recommendation/utils/clustering/custom_adaptive_dbscan.py:50`), which matches the tree only while that weight is 1.0.

## 8. Strategy: `stn`

Source: `back-end/src/recommendation/implementations/recomendation_by_stn.py:6-21`.

**Inputs:** `system_id` and `STN` from each selected plot.

**Algorithm:** collect the selected `(system_id, STN)` pairs, then keep every event plot whose pair is in that set.

**Output:** matching plots in event order, with their original columns. Selected plots are included if they are in the event with the same pair.

| Case | Behaviour |
|---|---|
| Selected plot has no `STN` key | `KeyError`, HTTP 500 |
| Selected plot is not in the event | Not detected; only its pair matters |
| Empty selection, called directly | `[]` |

In the scenario notebook, `STN` is assigned by cutting each sensor's rows into three consecutive chunks, regardless of target. In events generated that way, an STN group is not a track.

## 9. Strategy: `trackid`

Source: `back-end/src/recommendation/implementations/recomendation_by_track_id.py:6-44`.

**Inputs:** `plot_id` and `system_id` from each selected plot. The `track_id` comes from the event, not from the request.

**Algorithm:** join the selection to the event, collect the `track_id` values, and return every plot with one of them.

**Output:** matching plots in event order, with their original columns.

| Case | Behaviour |
|---|---|
| Selected plot has no track (`-1`) | `-1` is treated as a real ID, so **every** unassigned plot is returned |
| No selected plot is in the event | `[]` |
| Event has no plots | `ValueError`, HTTP 400 |
| Empty selection, called directly | `[]` |

The first case is common in the sample data. The loader looks for `plots_correlations.csv` (`back-end/config/app_config.yaml:10`), but four sample events ship `plot_correlations.csv` and `3.3.2025` has neither. In those five events every plot has `-1`, so `trackid` returns the whole event (**Observed**).

## 10. Strategy: `dbscan`

Source: `back-end/src/recommendation/implementations/dbscan.py:20-128`. See the note in [section 1](#1-at-a-glance): step 5 currently raises `AttributeError`.

**Inputs:** `plot_id`, `system_id`, `x`, `y`, `z` and `t` from each selected plot.

**Algorithm:**

1. Load the event and copy its plots.
2. Get the event's KD-tree and keep plots within 15000 of any selected plot ([section 6](#6-kd-tree-building-and-filtering)).
3. Set `cluster = -1` on all kept rows.
4. Compute `v_avg` and `eps` over the kept rows only.
5. For each selected plot not already in a cluster, start a new cluster and expand it.
6. Return every row whose `cluster` is not `-1`.

**Expansion** (`_expand_cluster`, `back-end/src/recommendation/implementations/dbscan.py:78-128`) is a breadth-first search. For each dequeued plot, every unassigned plot at a distance strictly less than the dequeued plot's `eps` joins the cluster, using that plot's `v_avg` and λ = 1.0. There is no minimum neighbour count, so despite its name this strategy is a chain of nearest links, not DBSCAN, and it does not call `custom_adaptive_dbscan`.

**Output:** clustered plots with `cluster` (0, 1, … by starting plot), `v_avg` and `eps`.

| Case | Behaviour |
|---|---|
| No event plot near the selection | `IndexError` from a debug check on row 0 (`back-end/src/recommendation/implementations/dbscan.py:52-54`), HTTP 500 |
| Selected plot not among the kept rows | As written, `ValueError` from the index lookup |
| Empty selection, called directly | `ValueError` |

**Observed** with the lookup temporarily pointed at the imported function, in memory only: five mid-track plots in each of four sample events returned 66 to 92 plots, all of the selected plots' target.

## 11. Strategy: `motion_vector`

Source: `back-end/src/recommendation/implementations/motion_vector_recommendation/recommendation.py:30-330`, with helpers in `back-end/src/recommendation/implementations/motion_vector_recommendation/clustering.py`, `back-end/src/recommendation/implementations/motion_vector_recommendation/vector_utils.py` and `back-end/src/recommendation/implementations/motion_vector_recommendation/validation.py`.

**Inputs:** `plot_id`, `system_id`, `x`, `y`, `z` and `t` from each selected plot.

It uses the whole event, without the KD-tree filter, to try to return a complete track (`back-end/src/recommendation/implementations/motion_vector_recommendation/recommendation.py:54-56`).

```mermaid
flowchart TD
    A[Load event; compute v_avg and eps for all plots] --> B[Split selection into user clusters]
    B --> C{More than 7 plots?}
    C -- no --> D[Expand, up to 9 attempts]
    D --> C
    C -- yes --> E[Compute motion vector and centre]
    C -- still no --> F[Reject: no vector, cluster label kept]
    E --> G[Adaptive DBSCAN on unassigned plots; IDs from 1000]
    F --> G
    G --> H[Match later event clusters to user clusters]
    H --> I[Return rows with cluster below 1000]
```

### Step 1: split the selection

`split_initial_clusters` (`back-end/src/recommendation/implementations/motion_vector_recommendation/clustering.py:14-82`) groups the selected plots by breadth-first search. Each group uses its first plot's `v_avg` and its `eps` times `EPS_SCALING_FACTOR` (1.5) throughout, with λ = 0.8. Group IDs are 0, 1, … and are written to the event's `cluster` column.

### Step 2: validate and expand

A cluster is valid with **more than** `MIN_VALID_CLUSTER_SIZE` (7) plots, so at least 8 (`back-end/src/recommendation/implementations/motion_vector_recommendation/validation.py:3-4`). Valid clusters are not expanded. Smaller ones are expanded up to `MAX_CLUSTER_EXPANSION_ATTEMPTS` (9) times (`back-end/src/recommendation/implementations/motion_vector_recommendation/recommendation.py:110-126`).

Each attempt uses the cluster's mean `v_avg` and mean `eps`, without the 1.5 factor. `expand_cluster` (`back-end/src/recommendation/implementations/motion_vector_recommendation/clustering.py:85-157`) searches outward from every member and adds a candidate when both hold:

- its space-time distance from the current member is at most `eps`, with λ = 1.0;
- its spatial distance from the cluster's mean position is at most `MAX_EUCLIDEAN_DISTANCE_TO_CENTER` (7000). The mean is recalculated for each dequeued member.

Candidates are unassigned plots plus those in other small user clusters.

Valid clusters are then renumbered from 0. A rejected cluster gets no motion vector, but its rows keep the ID from step 1, which has two effects:

- its plots are still in the final output;
- its ID can equal the renumbered ID of a valid cluster. Matching reads the vector from the first row with that ID, so if that row came from the rejected cluster, the valid cluster is skipped (`back-end/src/recommendation/implementations/motion_vector_recommendation/recommendation.py:219-225`).

**Observed** on a synthetic 30-plot track: selecting 9 of its plots returned all 30. Selecting an unrelated isolated pair first, then the same 9, returned only the 11 selected plots.

### Step 3: motion vector

`create_motion_vector` (`back-end/src/recommendation/implementations/motion_vector_recommendation/vector_utils.py:57-93`) uses the latest `MOTION_VECTOR_SIZE` (7) plots:

```text
speed     = |last position − first position| / (last t − first t)
direction = first right-singular vector of the centred positions (unit length)
vector    = direction · speed
centre    = mean of (x, y, z, t) over the 7 plots
```

The sign of a singular vector is arbitrary, and the code does not align it with the direction of travel, although the variable is named `aligned_vector`. **Observed:** over consecutive 7-plot windows in the seven sample events, 73 of 557 vectors (13%) pointed against the net displacement.

If all timestamps are equal, `sys.float_info.min` replaces the zero duration (`back-end/src/recommendation/implementations/motion_vector_recommendation/vector_utils.py:24`), giving an extremely large or infinite speed.

### Step 4: cluster the rest

Unassigned plots go through `custom_adaptive_dbscan` using the `v_avg` and `eps` already computed for the whole event. Cluster IDs start at `EVENT_CLUSTER_ID_START` (1000) (`back-end/src/recommendation/implementations/motion_vector_recommendation/recommendation.py:151-185`).

### Step 5: match event clusters

`_match_clusters` (`back-end/src/recommendation/implementations/motion_vector_recommendation/recommendation.py:187-299`) handles user clusters in ID order. For each event cluster not yet matched and with at least two plots:

1. Take the event cluster's centre: the mean of its earliest `REPRESENTATIVE_COM_SIZE` (8) plots.
2. Let `dt` be that centre's time minus the user centre's time. Skip if `dt ≤ 0`.
3. Skip if the space-time distance between the centres is over `SPATIOTEMPORAL_JUMP_LIMIT` (10000), using the average of both clusters' mean `v_avg` and λ = 1.0.
4. Extrapolate: `predicted = user centre + vector · dt`.
5. Measure the distance from `predicted` to the event centre. It must be below:

```text
limit(dt) = min(6000 + 750 · dt, 9000)        reaches 9000 at dt = 4
```

The closest passing cluster is merged, the vector and centre are recomputed from the merged plots, and the search repeats until nothing matches. This is what chains a track forward.

- **Matching only goes forward in time.** Earlier plots can join only through step 2. **Observed:** seeds from the middle of a synthetic 60-plot track returned no earlier plots.
- **`CENTER_MATCH_LAMBDA_T` has no effect.** The predicted time equals the event centre's time by construction, so the time term in step 5 is zero.
- **Matches can cross targets.** No target or sensor check is made. **Observed:** five seeds from the start of target 1 led mostly to target 2 plots in three of the four events tried.

### Output

Rows with `cluster < 1000`, a literal rather than `EVENT_CLUSTER_ID_START` (`back-end/src/recommendation/implementations/motion_vector_recommendation/recommendation.py:73`), with `cluster`, `v_avg` and `eps` added. Working columns are dropped.

| Case | Behaviour |
|---|---|
| Selected plot not in the event | `ValueError`, HTTP 400 |
| Cluster cannot reach 8 plots | Returned as far as it grew, without matching |
| Every plot already assigned | Works; there is nothing to match |
| Event has no plots | `KeyError`, HTTP 500 |
| Empty selection, called directly | `[]` |

## 12. Caches

All caches are in process memory: they are lost on restart and are not shared between processes.

| Cache | Key | Maximum entries | Invalidation |
|---|---|---|---|
| Events, `back-end/src/events_logic/event_cache.py:11` | `event_id` | 20 | `clear_event`, called after an event is submitted (`back-end/src/events_logic/events_api.py:119`), or LRU eviction |
| KD-trees, `back-end/src/recommendation/utils/tree_cache/build_tree_cache.py:14` | MD5 of the DataFrame's row hashes, including the index | 10 | LRU eviction only |
| `v_avg`, `back-end/src/recommendation/utils/compute_parameters_for_groups/compute_local_v_avg.py:10` | JSON of row positions, SHA-256 of the coordinates, radius and max velocity | 128 (literal) | LRU eviction only |
| `eps`, `back-end/src/recommendation/utils/compute_parameters_for_groups/compute_local_eps.py:11` | JSON of row positions and every `v_avg` rounded to 3 decimals | 128 (literal) | LRU eviction only |

**Events.** Editing a CSV on disk has no effect until the event is evicted, cleared or the server restarts.

**KD-trees.** The content-based key means changed data gets a new tree. `time_weight` is not in the key, so two different weights for the same data would share a tree; every current caller uses the same weight. `dbscan` caches one tree per event. `motion_vector` caches a tree of the unassigned rows, including their computed columns, so it is generally reused only when the same selection is repeated.

**`v_avg` and `eps`.** The key functions look for a field named `id` (`back-end/src/recommendation/utils/helpers/make_hashable_kay.py:12`, `back-end/src/recommendation/utils/helpers/make_hashable_kay.py:25`). Plots have `plot_id` instead, so the "ids" are just row positions 0, 1, 2, …

- For `v_avg` this is harmless, since the key also covers the coordinates, the only plot data the result depends on.
- For `eps` it is not. The result depends on positions and times, but the key has neither. Two sets with the same size and the same `v_avg` list share an entry. **Observed:** six co-located plots 1 s apart, then six 1000 s apart; the second set received 3244.7 from the cache instead of 3000.

Each cache uses a lock around lookups and inserts, but not during computation, so simultaneous misses can repeat work. The final KD-tree read is outside the lock (`back-end/src/recommendation/utils/tree_cache/build_tree_cache.py:62`).

## 13. Constants

`config_loader.py` merges every YAML file in `back-end/config/constants/` into one dictionary at import (`back-end/src/config/config_loader.py:18-29`). Modules copy the values into module-level names, so changes need a restart. If two files define the same key, whichever loads last wins; there are no duplicates today. A missing key gives `None`, and an unreadable file is reported on the console and treated as empty (`back-end/src/config/config_loader.py:9-16`).

Units are given only where a comment or docstring states them.

### In effect

| Constant | Value | Used at | Effect |
|---|---|---|---|
| `EVENTS_CACHE_MAXSIZE` | 20 | `back-end/src/events_logic/event_cache.py:11` | Events kept in memory. The code comment there says 10. |
| `DEFAULT_LAMBDA_T` | 0.8 | `back-end/src/recommendation/utils/processing/parameter_estimation_utils.py:57`, `back-end/src/recommendation/implementations/motion_vector_recommendation/clustering.py:18`, `back-end/src/recommendation/utils/clustering/custom_adaptive_dbscan.py:23` | Time weight; higher separates plots more by time |
| `VELOCITY_ALPHA` | 0.4 | `back-end/src/recommendation/utils/math/distance_metrics.py:131` | Higher lowers `v_avg` faster as density rises |
| `NO_CLUSTER` | -1 | `back-end/src/recommendation/implementations/dbscan.py:18`, `back-end/src/recommendation/implementations/motion_vector_recommendation/recommendation.py:19`, `back-end/src/recommendation/implementations/motion_vector_recommendation/clustering.py:12`, `back-end/src/recommendation/utils/clustering/custom_adaptive_dbscan.py:10` | Label for unassigned plots |
| `ADAPTIVE_RADIUS` | 5000 (unit not stated in code) | `back-end/src/recommendation/utils/processing/parameter_estimation_utils.py:53` | Radius for counting neighbours when computing `eps` |
| `MAX_CLUSTERING_EPSILON` | 3000 (unit not stated in code) | `back-end/src/recommendation/utils/processing/parameter_estimation_utils.py:54` | `eps` with no neighbours, and the numerator otherwise. Not a cap. |
| `ADAPTIVE_EPS_SCALING` | 3.5 | `back-end/src/recommendation/utils/processing/parameter_estimation_utils.py:56` | Multiplies `eps` when there is at least one neighbour |
| `DEFAULT_TIME_WEIGHT` | 1.0 | `back-end/src/recommendation/utils/tree_cache/build_tree_cache.py:30`, `back-end/src/recommendation/utils/tree_cache/build_tree_cache.py:71`, `back-end/src/recommendation/utils/clustering/custom_adaptive_dbscan.py:49`, `back-end/src/recommendation/implementations/dbscan.py:17` | Time multiplier in the KD-tree, and also λ in `dbscan` expansion |
| `DEFAULT_FILTER_RADIUS` | 15000 (unit not stated in code) | `back-end/src/recommendation/utils/tree_cache/build_tree_cache.py:70` | Neighbourhood that `dbscan` considers |
| `KDTREE_CACHE_MAXSIZE` | 10 | `back-end/src/recommendation/utils/tree_cache/build_tree_cache.py:14` | KD-trees kept in memory |
| `EPS_SCALING_FACTOR` | 1.5 | `back-end/src/recommendation/implementations/motion_vector_recommendation/clustering.py:53` | Widens `eps` when splitting the selection |
| `MAX_EUCLIDEAN_DISTANCE_TO_CENTER` | 7000 m | `back-end/src/recommendation/implementations/motion_vector_recommendation/clustering.py:91` | Limits how far a user cluster can expand |
| `MAX_KDTREE_RADIUS` | 15000 (unit not stated in code) | `back-end/src/recommendation/utils/clustering/custom_adaptive_dbscan.py:61`, `back-end/src/recommendation/utils/clustering/custom_adaptive_dbscan.py:78` | Candidate search radius in adaptive DBSCAN |
| `DBSCAN_MIN_SAMPLES` | 5 | `back-end/src/recommendation/utils/clustering/custom_adaptive_dbscan.py:22` | Neighbours needed to keep expanding |
| `MIN_VALID_CLUSTER_SIZE` | 7 | `back-end/src/recommendation/implementations/motion_vector_recommendation/recommendation.py:108`, `back-end/src/recommendation/implementations/motion_vector_recommendation/recommendation.py:112`, `back-end/src/recommendation/implementations/motion_vector_recommendation/recommendation.py:128` | A cluster needs more than this many plots |
| `MAX_CLUSTER_EXPANSION_ATTEMPTS` | 9 | `back-end/src/recommendation/implementations/motion_vector_recommendation/recommendation.py:112` | Expansion attempts for a small cluster |
| `EVENT_CLUSTER_ID_START` | 1000 | `back-end/src/recommendation/implementations/motion_vector_recommendation/recommendation.py:171`, `back-end/src/recommendation/implementations/motion_vector_recommendation/recommendation.py:203-204` | First event cluster ID. The output filter uses a literal 1000 instead. |
| `SPATIOTEMPORAL_JUMP_LIMIT` | 10000 m | `back-end/src/recommendation/implementations/motion_vector_recommendation/recommendation.py:208` | Maximum distance between matched centres |
| `MATCHING_LAMBDA_T` | 1.0 | `back-end/src/recommendation/implementations/motion_vector_recommendation/recommendation.py:263` | Time weight in the jump check |
| `DEFLECTION_BASE` | 6000 m | `back-end/src/recommendation/implementations/motion_vector_recommendation/recommendation.py:330` | Allowed prediction error at `dt = 0` |
| `DEFLECTION_PER_SECOND` | 750 (metres per second of gap) | `back-end/src/recommendation/implementations/motion_vector_recommendation/recommendation.py:330` | Growth of the allowed error |
| `DEFLECTION_MAX` | 9000 (unit not stated in code) | `back-end/src/recommendation/implementations/motion_vector_recommendation/recommendation.py:330` | Upper limit on the allowed error |
| `REPRESENTATIVE_COM_SIZE` | 8 | `back-end/src/recommendation/implementations/motion_vector_recommendation/vector_utils.py:33` | Earliest plots averaged for an event cluster's centre |
| `MOTION_VECTOR_SIZE` | 7 | `back-end/src/recommendation/implementations/motion_vector_recommendation/vector_utils.py:57` | Latest plots used for a motion vector |

### Defined but without effect

| Constant | Value | Referenced at | Why it has no effect |
|---|---|---|---|
| `K_NEIGHBORS` | 6 | `back-end/src/recommendation/utils/processing/parameter_estimation_utils.py:22` | Only used by `estimate_clustering_radius`, which is never called |
| `RADIUS_SCALING_FACTOR` | 1.5 | `back-end/src/recommendation/utils/processing/parameter_estimation_utils.py:22` | Same |
| `MIN_CLUSTERING_EPSILON` | 1000 | `back-end/src/recommendation/utils/processing/parameter_estimation_utils.py:44` | Same |
| `FALLBACK_VELOCITY` | 700.0 | `back-end/src/recommendation/utils/math/distance_metrics.py:104` | Only used by `calculate_average_velocity`, which is never called |
| `MINIMAL_VELOCITY` | 1.0 | `back-end/src/recommendation/utils/math/distance_metrics.py:127` | Same |
| `DEFAULT_AVG_VELOCITY` | 600.0 m/s | `back-end/src/recommendation/utils/math/distance_metrics.py:17`, `back-end/src/recommendation/utils/math/distance_metrics.py:41`, `back-end/src/recommendation/utils/processing/parameter_estimation_utils.py:55` | A default that every caller overrides |
| `MAX_POSSIBLE_VELOCITY` | 1000.0 | `back-end/src/recommendation/utils/math/distance_metrics.py:131` | A default overridden by the literal 1000 in `back-end/src/recommendation/utils/compute_parameters_for_groups/compute_local_v_avg.py:17` |
| `CENTER_MATCH_LAMBDA_T` | 0.3 | `back-end/src/recommendation/implementations/motion_vector_recommendation/recommendation.py:273` | Multiplies a time difference that is always zero |

### Values hard-coded in Python

| Value | Where | Meaning |
|---|---|---|
| 5000 | `back-end/src/recommendation/utils/compute_parameters_for_groups/compute_local_v_avg.py:16` | Neighbour radius for `v_avg` |
| 1000 | `back-end/src/recommendation/utils/compute_parameters_for_groups/compute_local_v_avg.py:17` | Maximum velocity for `v_avg` |
| 128 | `back-end/src/recommendation/utils/compute_parameters_for_groups/compute_local_v_avg.py:8`, `back-end/src/recommendation/utils/compute_parameters_for_groups/compute_local_eps.py:8` | Entries in the `v_avg` and `eps` caches |
| 1.0 | `back-end/src/recommendation/implementations/motion_vector_recommendation/clustering.py:140` | λ when expanding a user cluster |
| 1000 | `back-end/src/recommendation/implementations/motion_vector_recommendation/recommendation.py:73` | Output filter on cluster ID |

## 14. Adding a strategy

1. **Create the class** in `back-end/src/recommendation/implementations/`:

   ```python
   from typing import List
   from recommendation.abstract_recommendation_strategy import AbstractRecommendationStrategy
   from events_logic.event_cache import load_event


   class MyRecommendation(AbstractRecommendationStrategy):
       def recommend(self, event_id: str, selected_plots: List[dict]) -> List[dict]:
           df_plots = load_event(event_id).df_plots.copy()
           selected = {(p["plot_id"], p["system_id"]) for p in selected_plots}
           keys = zip(df_plots["plot_id"], df_plots["system_id"])
           mask = [key in selected for key in keys]
           return df_plots[mask].to_dict(orient="records")
   ```

2. **Register it** in `RECOMMENDATION_MAP` (`back-end/src/recommendation/recomendations_manager.py:7-12`). The key must be lower case, because the requested name is lower-cased before the lookup.
3. **Show it in the UI** by adding the same name to `RECOMMENDATIONS_NAMES` (`back-end/config/app_config.yaml:1`). No front-end change is needed.
4. **Put tunable values** in a YAML file in `back-end/config/constants/`, using key names not found in any other file there, and read them with `get_constants_config_value`.
5. **Add the name to `STRATEGIES`** in `back-end/scripts/benchmark_recommendations.py:48` to benchmark it.

Conventions to follow:

- Copy `df_plots` before changing it. The cached event is shared between requests.
- Return full plot records, including the selected plots, because the front end replaces the selection with the result.
- Return JSON-serialisable values. Drop array and object columns, as `motion_vector` does.
- Raise `ValueError` for bad input (HTTP 400). Other exceptions become HTTP 500.
- If you reuse `compute_list_eps`, read the note on its cache key in [section 12](#12-caches).

The repository has no automated tests for the engine.
