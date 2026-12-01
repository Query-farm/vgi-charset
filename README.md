<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Detect Text Encoding & Transcode to UTF-8 (Fix Mojibake) in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-charset/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-charset/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-charset/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-charset?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/charset/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-charset</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

A [VGI](https://query.farm) worker that brings **character-encoding detection**
and **UTF-8 transcoding** (mojibake repair) to DuckDB over Apache Arrow.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/charset/">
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

ATTACH 'charset' AS charset (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-charset'
);

-- List the supported encodings that can store 'naïve café' losslessly:
-- encode it into each label with transcode, decode it back with
-- to_utf8_from, and keep the labels whose round trip is exact (the decode-
-- only 'replacement' encoding has no encoder, so it is skipped).
SELECT label
FROM charset.main.supported_encodings
WHERE label <> 'replacement' AND charset.main.to_utf8_from(
  charset.main.transcode('naïve café', label),
  label
) = 'naïve café'
ORDER BY label;

-- Before exporting names to a windows-1252 system, flag the ones that would
-- not survive: encode each with transcode, decode the bytes back with
-- to_utf8_from, and compare with the original.
SELECT name,
  charset.main.to_utf8_from(
    charset.main.transcode(name, 'windows-1252'),
    'windows-1252'
  ) = name AS fits_1252
FROM (VALUES ('Café Müller'), ('Łódź'), ('東京'), ('Smith')) AS t(name)
ORDER BY name;

-- Reproduce double-encoding mojibake (UTF-8 bytes from transcode misread as
-- windows-1252 by to_utf8_from) and show fix_mojibake restoring the
-- original text.
SELECT original,
  charset.main.to_utf8_from(
    charset.main.transcode(original, 'utf-8'),
    'windows-1252'
  ) AS garbled,
  charset.main.fix_mojibake(garbled) AS repaired
FROM (
  VALUES ('Café'),
  ('Ünïcödé'),
  ('“smart quotes” — dash')
) AS t(original)
ORDER BY original;
```

## Documentation

- **[Orchard: Detect Text Encoding & Transcode to UTF-8 (Fix Mojibake)](https://query.farm/products/orchard/connectors/charset/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/charset/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make test       # cargo unit/integration tests + SQL E2E
make test-unit  # cargo test --workspace
make test-sql   # build release worker + DuckDB sqllogictest suite (haybarn-unittest)
make lint       # clippy (deny warnings) + rustfmt --check
make fmt        # rustfmt the workspace
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
