# For Maintainers

This page is for people maintaining the data, builders, and releases. End users should start with [Installation](Installation).

## Build one state

```sh
python3 scripts/fetch_freeman.py --state AZ
python3 scripts/build_rich_docs.py --state AZ
python3 scripts/build_packs.py --state AZ
python3 scripts/validate_packs.py
```

Generated archives are written beneath `dist/freeman/`. Source caches, images, PDFs, and finished ZIPs are intentionally kept out of Git; release ZIPs are published as GitHub Release assets.

## Data workflow

- `data/source/freeman/` caches downloaded state and regional pages.
- `data/freeman_review.csv` is the durable editorial dataset.
- Preserve the editorial fields `include`, `status`, `historical_name`, `notes`, and `source_url` when refreshing source data.
- Waypoint identifiers should remain readable, state-prefixed names.
- Rich histories should preserve narrative, captions, contributor credits, source links, and available authorized images.

## Nationwide builds and releases

Use `python3 scripts/fetch_freeman.py --all-states` to collect the 50-state dataset. Before publishing, validate the packs and run:

```sh
python3 scripts/prepare_release.py --tag vX.Y.Z
```

After reviewing the regenerated download index and checksums, publish with the same command plus `--publish`.

Read the repository's current [Development Guide](https://github.com/gmisner/historical-airfields-foreflight/blob/main/DEVELOPMENT.md), [Testing Guide](https://github.com/gmisner/historical-airfields-foreflight/blob/main/TESTING.md), and [Release Guide](https://github.com/gmisner/historical-airfields-foreflight/blob/main/RELEASING.md) before changing the workflow.
