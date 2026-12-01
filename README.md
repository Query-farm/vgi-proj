<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">CRS Transforms & Geodesic Distance in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-proj/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-proj/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-proj/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-proj?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/proj/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-proj</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A [VGI](https://query.farm) worker that brings **coordinate-reference-system
(CRS) transformations** and **accurate ellipsoidal geodesic distance** into
DuckDB/SQL. Give it coordinates and it reprojects them between any two CRSs,
projects lon/lat into the right UTM zone, converts to/from Web Mercator, and
measures true WGS84 geodesic distance and bearing — as plain SQL scalar
functions. It is backed by [`pyproj`](https://pypi.org/project/pyproj/)
(**MIT**), which wraps the **PROJ** C library; the `pyproj` wheel **bundles PROJ
and its data grids**, so there is **no separate native install**.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/proj/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'proj' AS proj (
  TYPE vgi,
  LOCATION 'uvx --from git+https://github.com/Query-farm/vgi-proj@v0.5.0 vgi-proj-worker'
);

-- Transform a WGS84 lon/lat point to Web Mercator metres.
SELECT proj.main.transform(-122.42, 37.77, 'EPSG:4326', 'EPSG:3857');

-- Get the UTM zone number for a San Francisco lon/lat.
SELECT proj.main.to_utm(-122.42, 37.77).zone;

-- Project a WGS84 point to Web Mercator via the shorthand.
SELECT proj.main.to_webmercator(-122.4194, 37.7749);
```

## Documentation

- **[Orchard: CRS Transforms & Geodesic Distance](https://query.farm/products/orchard/connectors/proj/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/proj/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make check   # everything CI runs: lint, unit tests, SQL tests, metadata lint
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
