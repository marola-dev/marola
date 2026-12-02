# MIP-0093: Four wave layers on marola.dev — ww3-gpu against NOAA GFS-Wave

| | |
|---|---|
| **Status** | Accepted (2026-12-02) |
| **Author** | Hoffmann |
| **Created** | 2026-12-02 |
| **Phase** | 3 (`docs/PHASES.md`) |
| **Related** | MIP-0091 (its §5.5 contract gains a plotted field), MIP-0038 (the shown disagreement), MIP-0052 (wave compute), MIP-0005 (the precomputed site), h0ffmann/ww3-gpu, [ondaseventos.ufsc.br](https://ondaseventos.ufsc.br) |
| **Effort** | L — four layers in two stages, one field artifact and a scorecard, and the daily owner-only job on piabrota3 |
| **Gain** | `user value`: a wave field with a direction the visitor can read, instead of five interpolated numbers; `community/outreach`: marola's own WW3 run shown beside NOAA's, with its method public |
| **Effort vs Gain** | `do next` once the `piabrota3` runner is registered; the layers ship against a fixture until the first real run |
| **Depends on** | the `piabrota3` self-hosted runner, ww3-gpu producing a gated field, NOAA's public GFS-Wave products (no key) |
| **Blocked by** | none |
| **Risk** | GFS-Wave is itself WW3, so the two layers agree by construction: the comparison shows resolution and forcing, not model skill, and a page that implies otherwise misleads |

### Readiness

| | |
|---|---|
| **Manually reviewed** | `yes — Hoffmann, 2026-12-02` |
| **Written by** | `Hoffmann, with opencode (DeepSeek V4.1 Flash)`, 2026-12-02 |
| **Tasks** | `MIP-0093.tasks.md`, not written — the rows are §5.6, in two stages: the first two layers, then the other two |
| **Tests** | `WaveFieldTests`, `WaveTicksTests`, `WaveDiffTests`, `WaveScoresTests`, and `front_check`'s layer assertions (§7) |
| **Spec-kit** | `none` |
| **Issues** | `not filed — the agent files one per §5.6 row` |

## 1. Summary

marola.dev gains **four wave layers** over the same sea and hour, and the first two deploy before the
other two. **Layers 1 and 2**: **marola's own run** (ww3-gpu, structured GPU and unstructured
Fortran) and **NOAA GFS-Wave**, each with significant height, peak period, direction and 10 m wind,
enough for the map to draw a field, direction ticks and a hover explanation. **Layers 3 and 4**:
the **difference** between them, cell by cell and as a domain summary, and the **scores** layer that
opens a per-lead scorecard — neither names a winner. A daily job on the owner's `piabrota3` box
produces both fields, with ww3-gpu in profile mode.

## 2. Motivation

Today the site's wave layer is not a forecast field: `front/src/Flow.elm` interpolates each beach's
own board reading (`wave_m`, `wave_dir_deg`, `swell_m`, `swell_period_s`, from Open-Meteo) into a
grid. There is no model output and nothing to compare. UFSC's `ondaseventos.ufsc.br` shows that a
WW3 field is readable as a map, and ww3-gpu already produces WW3 runs; what is missing is the
artifact between them and the two layers that draw it.

## 3. User-visible change

Four layers beside the layer buttons, each with its logo. Layers 1 and 2 draw a coloured height
field, the short ticks along each crest (perpendicular to the wave's travel) and one popup per cell;
layer 3 draws the difference; layer 4 sits in the same rail but behaves as a button and opens the
scorecard over the map. **Layers 1 and 2 deploy first; layers 3 and 4 follow in Stage B.**

```
[marola] waves, ww3-gpu       run 2026-12-02 00Z · +24 h · structured 1/12°
[NOAA]   waves, GFS-Wave      run 2026-12-02 00Z · +24 h · gsouth 0.25°
[≈]      waves, difference    ww3-gpu − GFS-Wave · +24 h
[≡]      waves, scores        ww3-gpu vs GFS-Wave
```

The fourth sits in the rail like the other three but behaves as a button: it opens a scorecard over
the map and paints nothing.
```
1,8 m · 9 s · from SE                     what this is ▸
ww3-gpu's own WW3 run on the owner's GPU, same domain and hour as NOAA's.
Both are WW3: differences are the grid and the wind, not one model being right.
Source: h0ffmann/ww3-gpu README, NOAA GFS-Wave .idx (checked 2026-12-02).
```

```
1,8 m vs 1,5 m → +0,3 m · 9 s vs 11 s → −2 s · SE vs SE, 4° apart
bias +0,12 m · RMSE 0,31 m · p95 0,58 m · 78 % of cells within 0,2 m
A difference is not a score: no buoy truth is attached yet (MIP-0091).
```

```
wave scores · ww3-gpu vs GFS-Wave · run 2026-12-02 00Z
lead     bias     MAE    RMSE     p95    within 0,2 m   |Δdir|
+03 h   +0,02   +0,18   +0,24    0,41   86 %           6°
+24 h   +0,12   +0,24   +0,31    0,58   78 %           9°
+72 h   +0,19   +0,33   +0,44    0,81   64 %           14°
A difference is not a score: no buoy truth is attached yet (MIP-0091).
```

## 4. Data sources and dependencies reviewed

### 4.1 NOAA GFS-Wave (the reference layer)

GRIB2 at
`https://nomads.ncep.noaa.gov/pub/data/nccf/com/gfs/prod/gfs.<yyyymmdd>/<hh>/wave/gridded/`,
with a `.idx` beside each file for ranged reads. Verified live on 2026-12-02: four cycles for
2026-12-01 (00, 06, 12, 18), files `gfswave.t<hh>z.<grid>.f<NNN>.grib2`, grids `global.0p16`,
`global.0p25`, `gsouth.0p25`, `atlocn.0p16`, `epacif.0p16`, `wcoast.0p16`, `arctic.9km`, out to
`f072` at least. The `.idx` names the fields: `HTSGW` (height), `PERPW` (peak period), `DIRPW` (peak
direction), `UGRD`/`VGRD`, `WIND`, plus three swell partitions. No key. US Government work; the
licence page was not fetched (Appendix). Pick: `gsouth.0p25`, the South Atlantic grid, because the
domain is Brazilian.

### 4.2 ww3-gpu (marola's own layer)

Fortran, MPI, NetCDF, Kokkos; the owner's RTX 4090 box. The structured path is the Kokkos/GPU one;
the unstructured path is Fortran PDLIB, `ww3_tp2.17` (`regtests/README.md`), because the GPU preset
refuses unstructured grids by design. Profile mode today is gprof on the Fortran build
(`scripts/profile_case.sh`, gprof TSV, `just port-score`); the Kokkos path has no gprof, so the
daily run profiles the unstructured half and times the GPU half. MIP-0091 §5.5 already contracts a
lake drop of `samples.parquet` + `manifest.json`; this MIP adds the plotted field beside it.

### 4.3 The UFSC viewer (the reference, not the source)

The owner names `ondaseventos.ufsc.br` as the plotting precedent. It did not answer on 2026-12-02
(301 then timeout), so its fields, cadence and licence were not checked and nothing is reused from
it: it is the UX precedent, not a data source.

## 5. Design

### 5.1 The artifact

One directory per cycle, an index and one file per step, so the layer fetches only the hour on
screen:

```
waves/<run_init>/<model>/<arm>/index.json
waves/<run_init>/<model>/<arm>/step-000.json   (+03 h each)
waves/<run_init>/scores.json                   (Stage B)
```

`index.json`: `schema`, `model` (`ww3-gpu` | `gfs-wave`), `arm`, `run_init`, `cycle`, `grid`,
`steps` (valid time, file), `source` (URL or commit), `licence`, `note`.
`step-NNN.json`: `valid_time`, `grid`, and flat arrays `hs_cm`, `tp_s`, `dir_deg` (direction the
waves come **from**), `u10_cms`, `v10_cms`.
`scores.json`: one row per lead — `valid_time`, `bias_cm`, `mae_cm`, `rmse_cm`, `p95_cm`,
`within_20cm`, `mean_abs_dir_deg`, `cells`, `direction_floor_cm` — written by the producer, because
the page cannot fetch every step to score them.

`grid` is `{type:"structured", lon0, lat0, dx, dy, nx, ny}` with row-major arrays, or
`{type:"unstructured", lat:[…], lon:[…]}`. The provider is sampled onto the ww3-gpu grid, so the
two layers share points, and the file says which grid it is. Quantised to whole cm, s, degrees and
0.1 m/s: ~250 KB per step at 1/12° over the RJ–SC shelf, which is small enough to cache.

### 5.2 The producer

`.github/workflows/waves.yml` in marola-site, `workflow_dispatch` plus a daily `schedule`, on
`runs-on: [self-hosted, piabrota3]` with the owner-only gate copied from `site.yml`. It fetches
`gsouth.0p25` for the cycle, runs ww3-gpu structured and unstructured on the same domain and hours,
writes both directories and `profile/<arm>.tsv` in Stage A, adds `scores.json` in Stage B, and
publishes to the `site-data` branch the site already reads (MIP-0005). ww3-gpu keeps its dispatch-only rule: only the site job gains a schedule,
and the runner must be up for it.

### 5.3 The page

`front/src/WaveField.elm` (decoder + units), `front/src/WaveLayer.elm` (the two sources, ticks,
popup), `front/src/WaveDiff.elm` (the third layer and its summary), `front/js/wave_grid_ffi.mjs`
(sources and line layers; the diff texture reuses the flow layer's canvas/ramp machinery), plus
`Wire`, `Effect`, `Msg`, `Update`, `Model`, `Config` (reuse `waveRamp`) and i18n keys. Ticks are a
short segment centred on the cell, perpendicular to the travel direction (`dir + 90°`), 0.6 of the
cell diagonal, drawn every Nth cell and culled by zoom. The hover text is curated with a source,
never generated.

The diff layer is computed in Elm from the two decoded fields, with no third artifact: per cell
`Δhs = marola − NOAA` in cm, `Δtp` in s and the circular `Δdir`; cells are classed `agree`
(`|Δhs| ≤ 0,2 m`), `close` (`≤ 0,5 m`) or `apart`, drawn on a diverging ramp centred at zero. Per
step it also reports bias, MAE, RMSE, p95 of `|Δhs|`, the share of cells within 0,2 m, and `|Δdir|`
only where both heights are at least 0,5 m, because direction on flat water is noise.

The fourth rail entry is a toggle: `front/src/WaveScores.elm` decodes `scores.json` and opens the
scorecard over the map; a second press, another layer, or Escape closes it. It paints nothing and
recomputes nothing — the numbers are the producer's — and it follows the rail's `aria-pressed`
convention.

### 5.4 Determinism and the LLM

None of it goes through an LLM: decode, projection, tick geometry, the diff arithmetic and the
colour ramp are Elm.

### 5.5 What is not changed

`Flow.elm`'s interpolated layer stays as it is; the new layers are a separate toggle pair.

### 5.6 Delivery in two stages

**Stage A — layers 1 and 2, deployed first:**

1. artifact + fixture, `front/` decoder and tests;
2. the two layers, ticks, popup, i18n, `front_check`;
3. the GFS-Wave fetch and the ww3-gpu run in `waves.yml`, `just runner-join` for the label, and the
   profile TSV beside the fields.

Stage A is done when both fields draw from a real run and `just quality` is green.

**Stage B — layers 3 and 4, later:**

4. the diff layer, its summary panel, `WaveDiffTests` and `front_check`'s third layer;
5. `scores.json` and the scorecard button, `WaveScoresTests`.

## 6. Scoring / safety impact

None: display only. `Swimability` and every note stay as they are, and the popup says a forecast is
not a swimming advisory. The diff layer reports bias, RMSE and the agree share, but no verdict: it
colours a difference, never a winner, and compares direction only above both heights' 0,5 m floor.
The scorecard is the same numbers per lead, labelled *agreement*, never the swim score. No
comparison score is shown until PNBOIA truth exists (MIP-0091).

## 7. Verification plan

Stage A:

- `WaveFieldTests`: index and step decode, structured and unstructured, units, an out-of-range file.
- `WaveTicksTests`: bearing is `dir + 90°`, length and culling.
- `front_check`: the page fetches both indexes, draws two wave sources, the toggle pair works, a bad
  file leaves the other layer drawn, the popup carries both sources.
- Live: one real cycle, the provider's `HTSGW` at three points against the artifact's values, and
  the two `run_init` values equal. Done = layers 1 and 2 on the map from a real run, `just quality`
  green, and the screenshot in the PR.

Stage B:

- `WaveDiffTests`: `Δdir` across the 360°→0° wrap, the 0,5 m direction floor, bias/MAE/RMSE/p95
  against a hand-computed pair, and the `agree`/`close`/`apart` thresholds at their edges.
- `WaveScoresTests`: `scores.json` decodes, units, a missing file, a lead with no cells.
- `front_check`: the diff layer draws and its summary reads, the fourth entry opens the scorecard, a
  second press or another layer closes it, and one field missing means "one forecast missing"
  instead of a diff or a scorecard.

## 8. Risks, limitations, and honest caveats

- **The alias.** GFS-Wave is WW3. The layers will mostly agree; the page must say the comparison is
  grid and forcing, not skill.
- **Publish lag.** At 02:47Z on 2026-12-02 the 00Z GFS directory had `atmos` only: the wave
  products arrive later. The job polls, or uses the previous cycle.
- **Uptime.** A daily schedule needs piabrota3 always on; today `site.yml` is manual-only for that
  reason.
- **Cost.** Profiling multiplies the Fortran run's wall time; the GPU half stays unprofiled.
- **False precision.** The diff inherits both files' quantisation (cm, s, degrees) and the
  provider's interpolation onto the ww3-gpu grid, so it shows tenths of a metre and a share, never a
  "skill" percentage.
- **A scorecard invites a winner.** Bias and RMSE over a difference are agreement numbers; without
  buoy truth they say nothing about which forecast is closer to the sea, and the panel says so.
- **Licence and marks.** NOAA data is public; its logo is not free to imply endorsement, so v1 uses
  a text badge and a neutral mark.

## 9. Alternatives considered

- **Open-Meteo Marine** (already in the boards): an aggregation at a point, no grid, no direction
  field; it cannot draw a layer.
- **WAM/ERA5 on Copernicus**: reanalysis, best for hindcast skill, needs a CDS key and is not a
  forecast.
- **GFS-Wave alone**: no marola model, so half the feature disappears.
- **ww3-gpu alone**: no independent reference.
- **A precomputed diff artifact**: the same numbers as Elm arithmetic, plus a file per step and a
  producer step to keep in sync; the two fields are already on the page.
- **Scoring every step in the browser**: 24 files at ~250 KB each to fill one table; the producer
  already holds both fields, so it writes `scores.json` instead.
- **Do nothing**: the wave layer stays five interpolated numbers.

## 11. Open questions

- **Domain and lead.** **Default:** the RJ–SC shelf at 1/12°, 72 h at 3 h, the owner decides the
  final box.
- **Where the fields live.** **Default:** the `site-data` branch; the B2 lake when MIP-0091 task 5
  lands.
- **The logos.** **Default:** a text badge with a neutral mark until the owner approves artwork.
- **The comparison wording.** **Default:** "same hour, two forecasts", no winner.
- **The diff's bands and floor.** **Default:** agree at 0,2 m, apart above 0,5 m, direction compared
  above 0,5 m; the owner moves them after a week of real runs if the map reads wrong.
- **Where the scorecard's numbers come from.** **Default:** the producer's `scores.json`; the browser
  never fetches every step to score them.

## Appendix

### Checked live

- `https://nomads.ncep.noaa.gov/pub/data/nccf/com/gfs/prod/gfs.20261202/` — 2026-12-02 02:47Z: lists
  `atmos` only, so the 00Z wave directory was not published yet.
- `…/gfs.20261201/00|06|12|18/wave/gridded/` — 2026-12-02: all four cycles present, `f072` present
  for `gsouth.0p25`.
- `gfswave.t00z.gsouth.0p25.f000.grib2.idx` — 2026-12-02: HTSGW, PERPW, DIRPW, UGRD, VGRD, WIND,
  and three swell partitions.
- ww3-gpu: `regtests/README.md` (the GPU preset refuses unstructured), `scripts/profile_case.sh`
  (gprof, Fortran only), `docs/GLOSSARY.md` (GFS-Wave's grids, read 2026-10-16).

### Not checked

- `ondaseventos.ufsc.br`: 301 then timeout on 2026-12-02; no field, cadence or licence read.
- NOAA's licence page and the GFS-Wave grid extents (no GRIB header fetched).
- ww3-gpu's exact NetCDF output names for `hs`, `tp`, `dir` at the pinned commit.
