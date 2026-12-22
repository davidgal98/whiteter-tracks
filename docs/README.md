# Project documentation

Track Whitener is a web app for reviewing recorded radar-like events. A user opens an event, sees its detections ("plots") on a 3D map, picks the ones that belong to one object, and saves them as a clean, smoothed track. Four recommendation strategies can suggest more plots for a selection.

These docs describe the code on `david-branch` as of 22 December 2026 (based on `preformance-test`, commit `7230ff6`).

| Page | Read it for |
|---|---|
| [Getting started](getting-started.md) | Installing, configuring and running the app |
| [Architecture](architecture.md) | How the parts fit together, and the main flows |
| [Features](features.md) | What exists today, and what state it is in |
| [Open problems](open-problems.md) | Known bugs and gaps, by priority |
| [Back end](backend.md) | Server, event cache, API reference |
| [Data model](data-model.md) | Event folders, file columns, how saves are written |
| [Recommendation engine](recommendation-engine.md) | The four strategies, formulas and constants |
| [Front end](frontend.md) | Pages, hooks, state, map layers |
| [Performance testing](performance-testing.md) | Benchmark tools and how to read their numbers |
| [Features to bring into FlexViz](flexviz-feature-transfer.md) | Proposal: what the FlexViz Data Whiter could take from this project |

New to the project? Read Getting started, Architecture, then the high-priority section of Open problems.

## How far to trust these docs

They were written by reading the source. The app itself was not run, in a browser or as a server. Some back-end and recommendation code was run directly against the sample events, using newer library versions than the project pins. Open problems says how each serious item was checked.

Line numbers refer to the commit above and will drift as the code changes.
