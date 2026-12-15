# GitHub Pages dashboard

The public dashboard is deployed from the checked-in `site/` directory to:

**https://jasonmiperez.github.io/nyc-mobility-observatory/**

The Pages workflow uploads this static directory. It does not run the taxi pipeline,
train models, download raw taxi records, or require a Python service in the browser.
Plotly is bundled, and application data URLs are relative so the dashboard works
under GitHub Pages' repository subpath.

## Published snapshot

This migration preserves the existing public export for snapshot
`20261030T191130-202b1964-f6a3f2`. The export manifest was compared byte-for-byte
with the previous live site's manifest before migration:

```text
SHA-256  0b9ce0d89ca55a643c2a42c246833e9f7cc14fc23c863fd4a78db1f00e8af147
```

The ten data-file digests in `site/export-manifest.json` were verified. These are
the retained aggregated analysis and benchmark results, not a fresh pipeline run.
The migration changes hosting; it does not update measurement dates or results.

## Preview and updates

```sh
python3 -m http.server 8000 --directory site
```

Open `http://localhost:8000/`. The production deployment also uses the
`/nyc-mobility-observatory/` subpath, which was checked separately during migration.

To change the displayed snapshot, regenerate an export with
`mobility.dashboard.static_export.export_public(snapshot_dir, destination_dist)`,
as described in [deployment instructions](deployment.md), review its manifest and data, and replace
the contents of `site/` in a normal commit. Changes to `site/` trigger the Pages
workflow; application source changes alone do not regenerate historical results.

The original CPU/GPU pipeline, benchmark methodology, and team contribution
credits remain in the repository. See [the original export provenance](publication.json)
and [native pipeline measurements](native-pipeline-results.md).
