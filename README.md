# NYC Mobility Observatory

[Explore the live dashboard](https://jasonmiperez.github.io/nyc-mobility-observatory/) | [Read the benchmark](docs/native-pipeline-results.md) | [Inspect the CUDA kernel](src/mobility/backends/kernels/fused_trip_features.cu)

How much time can a GPU save when a workload includes reading trip files,
preparing data, fitting models, and saving results?

This team project explores New York City yellow taxi activity from January
through June 2024 and compares CPU and GPU pipelines on the same inputs.
The dashboard shows historical trips, unusually busy hours, and connections
between taxi zones. It reads validated saved results; downloads, training,
and GPU jobs run separately.

| Six months of data | Result |
| --- | ---: |
| Official TLC source records | 20,332,093 |
| Median CPU runtime | 309.137 s |
| Median GPU runtime | 36.499 s |
| CPU/GPU runtime ratio | **8.47x** |

These medians cover three measured trials per backend on the same server with
four CPU threads. Timing starts with local raw files and ends with saved results.
Downloads, independent CPU reference checks, and website publication are excluded.
This is a historical taxi-analysis benchmark; it does not measure passenger wait
times or a live fleet-redistribution system.

**Try it in the browser.** Open the dashboard and choose **CPU & GPU performance**
to compare one, three, and six months of data. On **Overview**, narrow the date
range or select a taxi zone. Recorded pickups describe trips that took place;
they do not measure unmet demand. Statistical alerts require review before
assigning an explanation.

## My contribution and collaborators

I built the CPU and GPU data pipelines, benchmark comparisons, and validation.

Frontend contributions:

- **Airi Weng:** original standalone app and pitch designs in [airipitch_frontend](airipitch_frontend/).
- **Pablo Lara:** revised standalone app and pitch pages in [pablopitch_frontend](pablopitch_frontend/), integrated in [pull request #1](https://github.com/JasonMiPerez/nyc-mobility-observatory/pull/1).

The standalone frontend materials are included alongside the Python application.
The public website serves a compact interactive snapshot; the full Python app
supports additional hourly and date-specific origin-destination queries.

## Quick start: synthetic CPU demo

Use Python 3.11 or newer; the tested Mac environment uses Python 3.13.
No NYC data download or NVIDIA GPU is needed for this demo.

```bash
git clone https://github.com/JasonMiPerez/nyc-mobility-observatory.git
cd nyc-mobility-observatory
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[dev]'
mobility doctor
mobility demo
mobility dashboard
```

The demo prints `Synthetic demonstration:` followed by the saved snapshot path.
Open **http://127.0.0.1:8050** to explore the explicitly labeled **synthetic**
fixture. Stop the server with Control-C.

The fixture uses a separate workspace. Running it changes the active local
dashboard snapshot; existing real snapshots remain available and can be selected
with `mobility dashboard --snapshot PATH`.

The repository includes the application, CUDA sources, tests, configuration,
environment records, project documentation, and the static GitHub Pages export
in `site/`. Raw trip data, intermediate analysis artifacts, and installed
environments are excluded from Git. A fresh checkout needs the demo above or a
real-data pipeline run before serving the full Python dashboard. The checked-in
static site can be previewed directly using the [Pages instructions](docs/github-pages.md).

To run the tests:

```bash
python -m pytest -q
```

`environments/cpu-macos-py313.lock.txt` records the exact tested Mac environment,
including development/browser tools. To recreate that Mac/Python 3.13 environment,
install the lock file with
`python -m pip install -r environments/cpu-macos-py313.lock.txt`, then install this
project with `python -m pip install --no-deps -e .`.
The GPU environment is separate; follow [GPU setup](docs/gpu.md).

## Open a prepared local dashboard

From a project directory with its environment and published results available:

```bash
.venv/bin/python -m mobility dashboard
```

Open **http://127.0.0.1:8050**. Stop the server with Control-C.
You can also run `scripts/start_dashboard.command` from Finder or Terminal.

The six pages are Overview, Mobility patterns, Zones & connections, Unusual
activity, CPU & GPU performance, and Data & methods. Choose dates/zones and click
**Apply filters**. Trip-group summaries and graph ranks retain their labeled
model period. Published duration results appear separately from pickup-count
alerts; graph results add PageRank and categorical community maps. The performance
page separates stage timings from full raw-file pipeline trials. Older snapshots
explicitly identify results they do not contain.

## Measured pipeline results

The implementation includes trip clustering, separate pickup-count and
mean-duration anomaly detectors, weighted PageRank, Louvain communities, and
CPU/GPU performance experiments.

Native experiment `native-pipeline-484be339070f` passed all **24 trials**:
18 measured runs and six discarded warmups, on the same server with four CPU
threads. These are full local raw-file processing times through model analysis
and saved outputs; downloads, independent CPU reference checks and website
publication are outside the timer.

| Source months | CPU median seconds | GPU median seconds | CPU/GPU ratio |
|---|---:|---:|---:|
| January | 47.829 | 7.287 | 6.564x |
| January-March | 148.470 | 17.564 | 8.453x |
| January-June | 309.137 | 36.499 | **8.470x** |

The retained six-month GPU run `20261030T191130-202b1964` selected **eight clusters**
using April calibration and predicts **20,230,079 eligible trips**. Its model
`kmeans-336273a6b0eac929` has a silhouette of **0.283492** on 2,000 May-June trips.
It also produces **550 duration alert hours**, merged into **374 unreviewed
candidate incidents**, and executes cuGraph PageRank/Louvain on **263 mapped zones**.
It was selected as the first measured six-month GPU repetition, independently of
runtime. Matched inputs do not guarantee identical fitted clusters or equal quality;
the performance view includes each measured trial's model diagnostics.

The default `processing.execution_mode: native` has separate CPU and GPU
implementations. GPU bulk work now includes raw normalization, eligibility,
numeric sampling, training-only feature scaling and both anomaly detectors,
alongside cuDF aggregation, cuML clustering and cuGraph analysis. The CPU path
uses CPU libraries throughout. All nine measured CPU trials recorded enforced
CUDA import guards, no imported CUDA libraries and zero sampled process GPU memory.

See the [native scaling report](docs/native-pipeline-results.md),
[release results](docs/release-results.md) and [proposal audit](docs/proposal-coverage.md)
for scope and limitations. Recorded release verification: **187 local tests passed**, 28 GPU tests
were skipped on the Mac, and **27 actual server native checks passed**, in addition
to the 24 pipeline trials. Computation and deployment are separate steps.
The historical hybrid experiment's **1.025x** six-month ratio remains in its
[original report](docs/pipeline-scaling-results.md). It used a different execution
and sampling policy; its six-cluster fit and timings are not the native results.

## Reproduce the real study

Run these commands from the project directory with the environment active:

```bash
mobility --config configs/default.yaml data fetch
mobility zones prepare
mobility --config configs/default.yaml pipeline run --publish
mobility dashboard
```

The downloader verifies existing files rather than downloading them again.
Every run retains source checksums, the resolved config, quality counts, model
parameters, and validation results. Failed runs never replace the active website
snapshot. The pipeline prints its run directory on completion.

For a quick real-data check use `configs/january.yaml`. January alone cannot
support the configured later calibration/test periods, so it is labeled exploratory.
For a full-year study use `configs/full-year.yaml`. Batch sizes limit working
memory; the data and canonical outputs still need disk space. Duration anomalies
and zone-graph analysis are enabled in the default configuration.

```bash
mobility --config configs/default.yaml benchmark run --run artifacts/runs/RUN_ID --publish
mobility validate --run artifacts/runs/RUN_ID
mobility status
```

On a verified NVIDIA environment, add `--gpu` to the benchmark command. For the
GPU pipeline use `pipeline run --backend gpu`; set `processing.custom_cuda: true`
in a config to integrate the custom kernel. GPU-unavailable errors remain errors;
the GPU graph path requires cuGraph and does not silently fall back to NetworkX.

The stage benchmark above is separate from the full raw-file pipeline experiment.
On a prepared NVIDIA environment with the same six source months already acquired,
the latter can be reproduced with:

```bash
python scripts/benchmark_pipeline_scaling.py \
  --config configs/default.yaml \
  --output artifacts/pipeline-scaling-new \
  --month-counts 1 3 6 --backends cpu gpu --warmups 1 --repeats 3
```

The output directory must be new. Each trial uses a fresh process and records
its source identities, configuration, elapsed time, validation and resource samples.
Only completed, matching, correctness-validated measured trials support a ratio.
January and January-March lack the configured later evaluation periods; the
six-month case adds held-out evaluation work as well as more rows. See
[extended methods](docs/extended-methods.md) for the exact timing and memory scopes,
and the [native scaling report](docs/native-pipeline-results.md) for all
repetitions, interquartile ranges and sampled resource measurements.

## What to read in the code

| File or directory | Responsibility |
|---|---|
| `src/mobility/data/acquire.py` | Official downloads, resumable transfers, checksums, zones |
| `src/mobility/data/quality.py` | Source normalization, flags, endpoint eligibility, DST |
| `src/mobility/aggregate.py` | Independent endpoint counts, OD counts, exact daily histograms |
| `src/mobility/pipeline.py` | Bounded processing, reconciliation, immutable publication |
| `src/mobility/models/clustering.py` | Chronological KMeans, fixed study filters and bounded samples |
| `src/mobility/models/anomalies.py` | Seasonal pickup-count alerts and retrospective evaluation |
| `src/mobility/models/duration_anomalies.py` | Hourly mean-duration baselines, support rules and alerts |
| `src/mobility/models/graph_analysis.py` | Weighted PageRank, Louvain communities and CPU/GPU validation |
| `src/mobility/backends/` | Explicit GPU operations and guarded custom CUDA integration |
| `cuda/` | Standalone compiled CUDA correctness checks |
| `src/mobility/benchmarks/` | Matched stage workloads and full raw-file pipeline experiments |
| `src/mobility/serving/` | Safe, bounded queries over published results |
| `src/mobility/dashboard/` | Full Dash app and compact public snapshot export |
| `tests/` | Data semantics, leakage, publication, queries, models, GPU parity |

Read [methods](docs/methods.md) for analytical definitions and limitations,
[extended methods](docs/extended-methods.md) for duration alerts, zone graphs and
full-pipeline benchmarks,
[GPU setup](docs/gpu.md) for server work, and [deployment](docs/deployment.md)
for public/static and Python hosting. [Case studies](docs/case-studies.md) explain
three real alerts, [release results](docs/release-results.md) summarize the
measured validation and benchmark evidence, and the
[proposal audit](docs/proposal-coverage.md) distinguishes completed components
from remaining work. Dataset source: the
[official NYC TLC catalog](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page).

## Scope

Native GPU execution uses cuDF/CuPy for bulk preparation and anomaly scoring,
cuML for clustering and cuGraph for graph analysis. Host services still handle
file discovery/checksums, metadata, small calendar/zone inputs, orchestration and
reduced result finalization. Independent CPU reference checks run outside native
GPU benchmark timing. Each saved run records stage backends and row counts in
`execution_plan`; the website derives its labels from that evidence.

`processing.execution_mode: legacy` preserves the historical hybrid path, whose
CPU preparation, model sampling/scaling, anomaly scoring and internal graph
reference were included in its timings. Historical and native experiments must
not be pooled. Neither implementation assumes a small taxi-zone graph will
benefit from GPU execution.

Duration alerts compare hourly mean trip minutes within a pickup zone, weekday and
hour. Changes in route, distance or destination mix can change that mean without
establishing congestion. Community IDs are arbitrary labels, not ranked zone quality.
The study filters were revised after historical data inspection, so the resulting
chronological holdout is retrospective rather than a fresh prospective validation.

Team size and semester schedules are not requirements. Yellow taxis are the
supported source adapter; ride-hailing, weather, distributed execution, and
multi-GPU processing remain extensions. The code rejects unsupported source families.

All benchmark claims must identify their workload and timing scope. A faster
kernel does not imply an equally fast full pipeline. Recorded RSS and GPU memory
are sampled observations, not exact peaks; short spikes can be missed and RSS can
count shared pages more than once. The public static snapshot
offers a smaller, labeled filter set; the full Dash app supports detailed
hourly queries without sending raw trip tables to visitors.
