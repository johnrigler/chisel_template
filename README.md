# Chisel archive template

Reusable static Portal starter for `chisel_legacy` (before 2019 UTC) and
`chisel_YYYY` (one UTC calendar year). It starts with zero records.
The build derives the year from the repository name, not the creation date.
An unassigned name such as `chisel_template` can build only an empty catalog.

## Create an archive

1. Mark the source repository as a template in Settings > General.
2. Use this template to create a public archive repository with the desired name.
3. In the new repository choose Settings > Pages > Source > GitHub Actions.
4. In Actions, run **Deploy Chisel archive**, or push to main.
5. Verify the Pages site and the year boundary before ingesting real records.

GitHub does not automatically copy the Pages or template settings into generated repositories.

## Files

- `archive.json`: archive naming/time policy and pinned upstream core revision.
- `bundled.json`: empty starter snapshot; replace using Portal's SAVE BUNDLED.JSON button. Literal line breaks inside quoted titles are supported by Chisel, but are not strict JSON. The boot preview filters entries by archive year.
- `chisel.portal.config.json`: local catalog defaults, with automatic global discovery disabled.
- `data/manifest.json`: local catalog manifest.
- `data/index/portal.index.json`: initially empty Chisel-format index.
- `data/transactions/`: put chain-native raw transaction JSON here as referenced by index entries.
- `data/assets/`: optional local reconstructed media.
- `build_archive.py`: build-time assembly and UTC blockTime validation of listed index shards.
- `.github/workflows/pages.yml`: static site deployment.

The browser application is assembled from the pinned public Chisel repository
at deployment, rather than duplicated and updated independently in every archive.
No PHP, Node server, FileProxy or database is required to host the static files.
A locally assembled `_site` can also be published to IPFS.

## Build locally

```sh
git clone https://github.com/johnrigler/chisel.git core
git -C core checkout 7b3c6e1ea4ffe934aed55b885816691c8edb6ba8
python3 build_archive.py core _site chisel_2022
python3 -m http.server 8000 --directory _site
```

## Current limits

This is a starter, not a verified production archive. Build-time validation checks
the indexed block timestamps (Unix seconds), not independent blockchain proofs.
Unknown times are rejected rather than assigned arbitrarily. The archive does
not yet enforce an absolute runtime year restriction on all manual lookup,
wallet, cached identity, and direct transaction routes in the upstream app.
The core Portal and local vendor libraries are included in the build; ancillary
tool pages are not fully packaged. Test a deployed archive before using it for
historical ingestion. Do not populate the template itself with records.
