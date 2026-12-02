# MIP-0093: Two wave forecast layers on marola.dev — ww3-gpu against NOAA GFS-Wave

| | |
|---|---|
| **Status** | Draft |
| **Author** | Hoffmann |
| **Created** | 2026-12-02 |
| **Phase** | 3 (`docs/PHASES.md`) |
| **Related** | MIP-0091 (its §5.5 contract gains a plotted field), MIP-0038 (the shown disagreement), MIP-0052 (wave compute), MIP-0005 (the precomputed site), h0ffmann/ww3-gpu, [ondaseventos.ufsc.br](https://ondaseventos.ufsc.br) |
| **Effort** | L — two site layers, one field artifact, and a daily owner-only job on piabrota3 |
| **Gain** | `user value`: a wave field with a direction the visitor can read, instead of five interpolated numbers; `community/outreach`: marola's own WW3 run shown beside NOAA's, with its method public |
| **Effort vs Gain** | `do next` once the `piabrota3` runner is registered; the layers ship against a fixture until the first real run |
| **Depends on** | the `piabrota3` self-hosted runner, ww3-gpu producing a gated field, NOAA's public GFS-Wave products (no key) |
| **Blocked by** | none |
| **Risk** | GFS-Wave is itself WW3, so the two layers agree by construction: the comparison shows resolution and forcing, not model skill, and a page that implies otherwise misleads |

### Readiness

| | |
|---|---|
| **Manually reviewed** | `no` |
| **Written by** | `Hoffmann, with opencode (DeepSeek V4.1 Flash)`, 2026-12-02 |
| **Tasks** | `MIP-0093.tasks.md`, not written — the rows are §5.6 |
| **Tests** | `WaveFieldTests`, `WaveTicksTests`, and `front_check`'s two-layer assertions (§7) |
| **Spec-kit** | `none` |
| **Issues** | `not filed — Draft` |

## 1. Summary

marola.dev gains two forecast layers over the same sea and hour: **marola's own run** (ww3-gpu,
structured GPU and unstructured Fortran) and **NOAA GFS-Wave**, each with significant height, peak
period, direction and 10 m wind, enough for the map to draw a field, direction ticks and a hover
explanation. A daily job on the owner's `piabrota3` box produces both, with ww3-gpu in profile mode.

## 2. Motivation

Today the site's wave layer is not a forecast field: `front/src/Flow.elm` interpolates each beach's
own board reading (`wave_m`, `wave_dir_deg`, `swell_m`, `swell_period_s`, from Open-Meteo) into a
grid. There is no model output and nothing to compare. UFSC's `ondaseventos.ufsc.br` shows that a
WW3 field is readable as a map, and ww3-gpu already produces WW3 runs; what is missing is the
artifact between them and the two layers that draw it.

## 3. User-visible change

Two entries beside the layer buttons, each with its logo, and on the map a coloured height field,
short ticks along each crest (perpendicular to the wave's travel) and one popup per cell:

```
[marola] waves, ww3-gpu       run 2026-12-02 00Z · +24 h · structured 1/12°
[NOAA]   waves, GFS-Wave      run 2026-12-02 00Z · +24 h · gsouth 0.25°
```

```
1,8 m · 9 s · from SE                     what this is ▸
ww3-gpu's own WW3 run on the owner's GPU, same domain and hour as NOAA's.
Both are WW3: differences are the grid and the wind, not one model being right.
Source: h0ffmann/ww3-gpu README, NOAA GFS-Wave .idx (checked 2026-12-02).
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
```

`index.json`: `schema`, `model` (`ww3-gpu` | `gfs-wave`), `arm`, `run_init`, `cycle`, `grid`,
`steps` (valid time, file), `source` (URL or commit), `licence`, `note`.
`step-NNN.json`: `valid_time`, `grid`, and flat arrays `hs_cm`, `tp_s`, `dir_deg` (direction the
waves come **from**), `u10_cms`, `v10_cms`.

`grid` is `{type:"structured", lon0, lat0, dx, dy, nx, ny}` with row-major arrays, or
`{type:"unstructured", lat:[…], lon:[…]}`. The provider is sampled onto the ww3-gpu grid, so the
two layers share points, and the file says which grid it is. Quantised to whole cm, s, degrees and
0.1 m/s: ~250 KB per step at 1/12° over the RJ–SC shelf, which is small enough to cache.

### 5.2 The producer

`.github/workflows/waves.yml` in marola-site, `workflow_dispatch` plus a daily `schedule`, on
`runs-on: [self-hosted, piabrota3]` with the owner-only gate copied from `site.yml`. It fetches
`gsouth.0p25` for the cycle, runs ww3-gpu structured and unstructured on the same domain and hours,
writes both directories plus `profile/<arm>.tsv`, and publishes to the `site-data` branch the site
already reads (MIP-0005). ww3-gpu keeps its dispatch-only rule: only the site job gains a schedule,
and the runner must be up for it.

### 5.3 The page

`front/src/WaveField.elm` (decoder + units), `front/src/WaveLayer.elm` (the two sources, ticks,
popup), `front/js/wave_grid_ffi.mjs` (source and line layers), plus `Wire`, `Effect`, `Msg`,
`Update`, `Model`, `Config` (reuse `waveRamp`) and i18n keys. Ticks are a short segment centred on
the cell, perpendicular to the travel direction (`dir + 90°`), 0.6 of the cell diagonal, drawn every
Nth cell and culled by zoom. The hover text is curated with a source, never generated.

### 5.4 Determinism and the LLM

None of it goes through an LLM: decode, projection, tick geometry and colour ramp are Elm.

### 5.5 What is not changed

`Flow.elm`'s interpolated layer stays as it is; the new layers are a separate toggle pair.

### 5.6 Tasks, in order

1. artifact + fixture, `front/` decoder and tests;
2. the two layers, ticks, popup, i18n, `front_check`;
3. the GFS-Wave fetch and the ww3-gpu run in `waves.yml`, `just runner-join` for the label;
4. profile TSV beside the fields, and the page's "profile" link.

## 6. Scoring / safety impact

None: display only. `Swimability` and every note stay as they are, and the popup says a forecast is
not a swimming advisory. No comparison score is shown until PNBOIA truth exists (MIP-0091).

## 7. Verification plan

- `WaveFieldTests`: index and step decode, structured and unstructured, units, an out-of-range file.
- `WaveTicksTests`: bearing is `dir + 90°`, length and culling.
- `front_check`: the page fetches both indexes, draws two wave sources, the toggle pair works, a bad
  file leaves the other layer drawn, the popup carries both sources.
- Live: one real cycle, the provider's `HTSGW` at three points against the artifact's values, and
  the two `run_init` values equal. Done = both layers on the map from a real run, `just quality`
  green, and the screenshot in the PR.

## 8. Risks, limitations, and honest caveats

- **The alias.** GFS-Wave is WW3. The layers will mostly agree; the page must say the comparison is
  grid and forcing, not skill.
- **Publish lag.** At 02:47Z on 2026-12-02 the 00Z GFS directory had `atmos` only: the wave
  products arrive later. The job polls, or uses the previous cycle.
- **Uptime.** A daily schedule needs piabrota3 always on; today `site.yml` is manual-only for that
  reason.
- **Cost.** Profiling multiplies the Fortran run's wall time; the GPU half stays unprofiled.
- **Licence and marks.** NOAA data is public; its logo is not free to imply endorsement, so v1 uses
  a text badge and a neutral mark.

## 9. Alternatives considered

- **Open-Meteo Marine** (already in the boards): an aggregation at a point, no grid, no direction
  field; it cannot draw a layer.
- **WAM/ERA5 on Copernicus**: reanalysis, best for hindcast skill, needs a CDS key and is not a
  forecast.
- **GFS-Wave alone**: no marola model, so half the feature disappears.
- **ww3-gpu alone**: no independent reference.
- **Do nothing**: the wave layer stays five interpolated numbers.

## 11. Open questions

- **Domain and lead.** **Default:** the RJ–SC shelf at 1/12°, 72 h at 3 h, the owner decides the
  final box.
- **Where the fields live.** **Default:** the `site-data` branch; the B2 lake when MIP-0091 task 5
  lands.
- **The logos.** **Default:** a text badge with a neutral mark until the owner approves artwork.
- **The comparison wording.** **Default:** "same hour, two forecasts", no winner.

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
