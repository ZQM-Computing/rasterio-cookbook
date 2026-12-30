# Installation and runtime prerequisites

## Supported local environment

- Python 3.11 or newer.
- Python 3.11 resolves Rasterio 1.4.x; Python 3.12+ resolves Rasterio 1.5.x. Rasterio 1.5+ requires Python >=3.12, NumPy >=2, and GDAL >=3.8.
- Rasterio with its compatible GDAL runtime and NumPy.
- The repository's `requirements-test.txt` for the configured pytest suite.

Create an isolated environment:

Linux/macOS:
```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements-test.txt
python -m pytest -q
```

Windows PowerShell:
```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements-test.txt
python -m pytest -q
```

The tested synthetic path covers examples 01–03: read/write, windowed reads, and reprojection. The tests run in temporary directories and check dimensions, CRS, pixel values, NoData, and transformed values. Example 04 is design-only and is not executed by the test suite.

Rasterio wheels bundle or link to GDAL components according to the published build. Do not independently install a mismatched system GDAL Python binding into the same environment. Verify the runtime loaded by Rasterio:

```bash
python -c "import rasterio; print(rasterio.__version__, rasterio.__gdal_version__)"
```

**Status: README documents a synthetic test path and configured test requirements; this audit did not perform a clean install.**
