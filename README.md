# Rasterio Cookbook — read, window, and reproject reproducible raster data

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

A practical **Rasterio cookbook** for Python raster workflows. The repository currently contains three executable, synthetic-data examples for GeoTIFF read/write, windowed reads, and reprojection, plus a design-only COG-layout example (04) that is not yet executed or covered by tests. Validate each pattern against your own data, software versions, and operating environment before adopting it.


## Purpose and scope

A practical Rasterio cookbook for reproducible Python raster workflows. The repository contains three executable synthetic-data examples for GeoTIFF read/write, windowed reads, and reprojection, plus a design-only COG-layout example that is not executed or covered by tests. It is intended for Python geospatial developers; it does not provide real-world raster data or establish production readiness.

Python geospatial developers who need reproducible examples for reading, writing, and processing raster data.

## Status

**Status:** Active, public. Three executable synthetic-data patterns (01–03) and automated tests are implemented; pattern 04 is present as design-only code and is not executed or covered by tests.

**Scope:** Rasterio examples and regression tests. This repository is part of the [ZQM Computing geospatial cookbook series](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Evidence boundary:** The examples use generated synthetic rasters. CI runs the repository's configured tests; passing those tests does not establish production readiness, COG conformance, performance at scale, or suitability for every dataset.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

## Prerequisites

- Python 3.11 or newer; the dependency constraints select Rasterio 1.4.x on Python 3.11 and Rasterio 1.5+ on Python 3.12+.
- Rasterio and its compatible GDAL runtime
- NumPy (Rasterio 1.5+ requires NumPy 2+).

For local testing, install the test dependencies:

```bash
python -m pip install -r requirements-test.txt
python -m pytest -q
```

The examples create their own synthetic input data; no external raster download is required.

## Quickstart

The runtime-tested path covers synthetic examples 01–03 only. From the repository root:

```bash
python -m pip install -r requirements-test.txt
python -m pytest -q
```

The test suite runs the read/write, windowed-read, and reprojection examples in temporary directories and checks output dimensions, CRS, pixel values, NoData, and finite transformed values. To run an example manually, use a disposable working directory because scripts write beneath `./output` relative to the current directory. Example 04 is design-only, is not executed by the tests, and its layout checks are explicitly not full COG conformance. Do not present it as validated.

## Examples / Patterns

### Implemented patterns

| # | Example | What it demonstrates |
|---|---|---|
| 01 | [examples/01-read-write/run.py](examples/01-read-write/run.py) | Create a deterministic GeoTIFF, inspect metadata, write a pixel copy, and verify CRS and pixel equality. |
| 02 | [examples/02-windowed-reads/run.py](examples/02-windowed-reads/run.py) | Create a tiled 512 × 512 GeoTIFF, read 128 × 128 windows, accumulate values, and compare the result with the expected total. |
| 03 | [examples/03-reprojection/run.py](examples/03-reprojection/run.py) | Reproject a synthetic EPSG:4326 raster to EPSG:3857 with an explicit destination grid and NoData preservation checks. |
| 04 | [examples/04-cog-pairing/run.py](examples/04-cog-pairing/run.py) | Write a COG-layout GeoTIFF (tiled, overviews, deflate), check its layout, and document the gap to full COG conformance. Design-only — not executed, not covered by tests. |

Run an example from the repository root:

```bash
python examples/01-read-write/run.py
python examples/02-windowed-reads/run.py
python examples/03-reprojection/run.py
python examples/04-cog-pairing/run.py
```

Each example writes outputs in its current working directory. To keep the repository checkout clean, run it from a temporary directory, for example:

```bash
mkdir -p /tmp/rasterio-cookbook-run
cd /tmp/rasterio-cookbook-run
python /path/to/rasterio-cookbook/examples/01-read-write/run.py
python /path/to/rasterio-cookbook/examples/02-windowed-reads/run.py
```

Replace `/path/to/rasterio-cookbook` with the absolute path to your checkout.

## Validation

### Validation

- [tests/test_examples.py](tests/test_examples.py) checks Python syntax and executes all three examples in temporary directories.
- [requirements-test.txt](requirements-test.txt) declares the test dependencies.
- [.github/workflows/tests.yml](.github/workflows/tests.yml) runs the test suite on pull requests and pushes to the default branch.

The tests verify selected behavior for these three examples. They do not yet test reprojection, COG conformance, remote range requests, large-raster performance, or a broad Rasterio/GDAL version matrix. Example 04 is not covered by the test suite: it is a design-only pattern (gate 1 target) until it is executed against a fleet Rasterio environment.

## Coordinate reference systems and spatial semantics

### Coordinate reference systems and spatial semantics

The tested examples use EPSG:4326 for the synthetic source raster and EPSG:3857 for the windowed/reprojected outputs. Example 03 explicitly computes a destination grid and preserves NoData `-9999.0`; the test checks destination CRS, dimensions, transform sign/finite values, valid pixels, and finite pixel values. EPSG:4326 coordinates are angular degrees; EPSG:3857 uses projected metres with scale distortion and is not a universal measurement CRS. Choose a projection appropriate to the study area for area/distance analysis and record vertical datum/units when elevation is involved. Example 04's EPSG:4326 layout fixture does not establish full COG conformance.

## Data provenance and licensing

### Data provenance and licensing

Examples 01–04 generate deterministic synthetic rasters; no external raster download or real geographic evidence is required. The synthetic transforms/coordinates are fixtures only. For real rasters, record provider/source, acquisition date, license, checksum, native CRS, transform, resolution, nodata, band semantics, and processing lineage. Repository code is MIT-licensed; Rasterio, GDAL, NumPy, codecs, and external datasets retain their own terms.

## Performance and operational limits

### Performance and operational limits

The tests validate small synthetic rasters and a bounded benchmark run; they do not establish production-scale throughput, memory requirements, remote range-request behavior, or performance across a broad Rasterio/GDAL matrix. The window-size benchmark verifies equivalent pixel sums and reports timing observations; it does not assert a universal winner. Cache, compression, block alignment, storage, and hardware affect results. Example 04 remains unexecuted and its layout checks are not a substitute for full COG validation with an appropriate conformance tool.

### Window-size benchmark

The windowed-read example uses native GeoTIFF blocks for its default processing path. To compare that strategy with smaller or larger logical windows on your own hardware, run:

```bash
python examples/02-windowed-reads/benchmark.py --width 8192 --height 8192 --block-size 256 --window-sizes 64 128 256 512 1024 --repeats 5 --cache-mb 256
```

The benchmark writes a deterministic compressed synthetic raster in a temporary directory, runs each read strategy against the same data, verifies the exact pixel sum on every repeat, and reports median/min/max elapsed time and window count. It reports observations rather than asserting a performance winner: GDAL's block cache, compression, storage, memory, and window alignment affect results. Keep dimensions and cache settings identical when comparing runs; record Rasterio/GDAL versions and hardware alongside results. Start with modest dimensions before increasing memory and disk requirements.

## Security

### Security

Treat raster paths, remote URLs, metadata, and output locations as untrusted. Run examples in a controlled working directory and avoid overwriting source data. Do not embed credentials in URLs or committed configuration. Review geospatial metadata and derived rasters for sensitive location or infrastructure information before sharing. Remote range requests and cloud-object authentication are not validated by the current tests.

## Relationships

### Relationships

- **COG creation and validation:** [COG cookbook](https://github.com/ZQM-Computing/cog-cookbook) covers cloud-optimized raster workflows; this repository's example 04 is not yet a full COG conformance test.
- **Raster serving:** [TiTiler cookbook](https://github.com/ZQM-Computing/titiler-cookbook) documents design-stage raster APIs; no runtime integration is validated here.
- **General raster/vector tooling:** [GDAL cookbook](https://github.com/ZQM-Computing/gdal-cookbook) documents adjacent conversion and reprojection patterns.
- **Documentation relationship:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) indexes the series.

### Related cookbooks

- [COG Cookbook](https://github.com/ZQM-Computing/cog-cookbook) — Cloud Optimized GeoTIFF creation and validation.
- [GDAL Cookbook](https://github.com/ZQM-Computing/gdal-cookbook) — GDAL/OGR conversion, reprojection, and raster/vector utilities.
- [TiTiler Cookbook](https://github.com/ZQM-Computing/titiler-cookbook) — Dynamic map tiles and cloud-native raster serving.

## Maintenance

### Maintenance

Maintained independently by ZQM Computing. The tests use Python 3.11 and the versions pinned in `requirements-test.txt`; record the Rasterio/GDAL/NumPy combination when changing dependencies. CI runs on the self-hosted Linux runner. Patterns 01–03 are tested against synthetic fixtures; pattern 04 remains design-only until executed and separately validated for COG conformance.

### Roadmap

1. Add a COG creation/validation example that checks the produced layout and documents the distinction between metadata checks and full conformance. — Landed as design-only example 04; execution and test coverage remain open.
2. Expand tests across supported Rasterio/GDAL environments and add failure-path coverage where it provides meaningful assurance.

## Contributing

Contributions should include reproducible examples and tests that validate output data, CRS, dimensions, and failure behavior. Document runtime assumptions and avoid describing an example as production-ready without corresponding evidence.

Report security issues to <zqmcomputing@gmail.com>; please do not open a public issue for them.

## License

### License

MIT — see [LICENSE](LICENSE). Rasterio, GDAL, NumPy, codecs, and datasets retain their own terms.
